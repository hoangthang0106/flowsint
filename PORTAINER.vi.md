# Flowsint — triển khai Portainer (Docker Standalone)

Cấu hình riêng: `docker-compose.portainer.yml`. Không sửa compose gốc.
Mặc định dùng image release bảo mật [1.2.14](https://github.com/flowsint/flowsint/releases/tag/v1.2.14), tag không có chữ v. Hai image chính dùng namespace GHCR mới `flowsint`, theo [thay đổi upstream ngày 07/12/2026](https://github.com/flowsint/flowsint/commit/c763ff724e20f5d560be6b3aed25f7df16a40042). Namespace cũ `reconurge` không có image đã yêu cầu trong lần deploy thực tế. Nếu đã đặt `FLOWSINT_IMAGE_OWNER`, đổi thành `flowsint`. Kiểm tra tag `1.2.14` trên Docker host trước khi deploy bằng `docker manifest inspect ghcr.io/flowsint/flowsint-app:1.2.14` và `docker manifest inspect ghcr.io/flowsint/flowsint-api:1.2.14`. Không dùng latest cho ứng dụng.


## Cài nhanh — lưu trữ mặc định của Docker, tự sinh secret

Nếu dùng `docker-compose.portainer-default.yml` (Docker Standalone), chọn Repository URL `https://github.com/hoangthang0106/flowsint`, ref `refs/heads/main`, Stack name `flowsint`. Chỉ cần nhập `FLOWSINT_BIND_IP` là IP LAN của Docker host. Port mặc định 18905, image owner `flowsint`, version 1.2.14. Không cần FLOWSINT_DATA_DIR hoặc tạo key thủ công. Service init-secrets chạy offline một lần, tự sinh mật khẩu PostgreSQL/Neo4j và hai key bảo mật, lưu trong ba named volume pg_secret, neo4j_secret, app_secrets. Trạng thái init-secrets Exited (0) là bình thường. Giữ nguyên các volume secret khi cập nhật, sao lưu cùng database; không xoá/prune. Nếu đã khởi tạo database với cấu hình cũ, giữ nguyên bốn biến secret cũ trong Portainer ở lần chuyển đổi đầu tiên: initializer sẽ dùng lại chúng. Không tự sinh lại nếu đã có dữ liệu. Không chuyển từ bản bind HDD sang bản default nếu chưa migrate. Sau khi có tài khoản, đặt FLOWSINT_ALLOW_REGISTRATION=0 rồi redeploy.

Các mục bên dưới áp dụng cho bản HDD thủ công `docker-compose.portainer.yml`.

## Mạng Docker: không tạo subnet mới

Các compose Portainer dùng đúng mạng Docker `bridge` có sẵn. Chỉ gateway nhận một IP nội bộ Docker; PostgreSQL, Redis, Neo4j, API, worker và web chia sẻ network namespace của gateway. Không khai báo IP tĩnh, không tạo bridge/subnet/VLAN mới. Database/API chỉ lắng nghe loopback trong namespace đó. Chỉ gateway publish web port.

**Nếu đã chạy bản trước:** remove đúng stack `flowsint` và các network cũ `flowsint_backend`, `flowsint_frontend` nếu vẫn còn; không xóa volume hoặc secret. Không prune network Docker toàn hệ thống. Kiểm tra subnet bridge hiện có bằng `docker network inspect bridge --format '{{range .IPAM.Config}}{{.Subnet}}{{end}}'` trước khi deploy; nếu bridge hiện có chồng LAN/VLAN, dừng lại. Khi cập nhật gateway, redeploy toàn stack để mọi container chia sẻ đúng namespace.

## 1. Kiểm tra trước khi cài

Chạy trên **máy Linux đang chạy Docker** (không phải GUI Proxmox nếu Docker ở VM/LXC):

```bash
docker ps --format 'table {{.Names}}\t{{.Ports}}'
sudo ss -lntup | grep ':18905\b' || true
ip -4 addr
ip route
docker network ls
```

Port 18905 là đề xuất; nếu đã sử dụng, chọn port trống và đặt FLOWSINT_PORT tương ứng. Chọn IP LAN tĩnh thực sự gắn trên host Docker (10.x, 172.16–31.x hoặc 192.168.x); không dùng IP WAN hay 0.0.0.0. Kiểm tra mạng bridge Docker không chồng subnet LAN/VLAN (đặc biệt các mạng Proxmox hiện có). Không dùng network_mode: host hoặc subnet tĩnh đoán trước.

## 2. Tạo thư mục HDD và secret

Bên dưới là lệnh mẫu; thay đường dẫn HDD thực tế **đã mount** trên host Docker, không dùng nguyên đường dẫn ví dụ nếu không tồn tại. Dùng ổ HDD local hỗ trợ quyền Linux và fsync; không dùng SMB share trực tiếp cho database. Kiểm tra trước khi tạo thư mục:

```bash
HDD=/duong-dan-HDD-thuc-te
findmnt -T "$HDD"
df -hT "$HDD"
# Chỉ tiếp tục khi nhìn thấy đúng filesystem HDD, không phải root/SSD.
DATA="$HDD/flowsint"
sudo mkdir -p "$DATA"/{postgres,redis,neo4j/{data,logs,import,plugins}}
sudo chmod 700 "$DATA"
echo "$DATA"
```

Thư mục phải tồn tại trước khi deploy; Compose không tự tạo bind path nếu HDD mất mount. Docker images và log Docker vẫn nằm trong Docker data-root của host. Không xóa hoặc đổi data directory sau khi đã phát sinh dữ liệu. Nếu cần mount ổ tự động sau reboot, cấu hình và kiểm tra mount HDD trước khi Docker khởi động. Nếu Docker là VM/LXC, HDD phải được mount/đưa vào đúng VM/LXC đó.

Tạo 4 giá trị bí mật trên máy chủ (mỗi lệnh tạo một giá trị riêng, ghi lại ở nơi bảo mật):

```bash
echo "POSTGRES_PASSWORD=$(openssl rand -hex 32)"
echo "NEO4J_PASSWORD=$(openssl rand -hex 32)"
echo "AUTH_SECRET=$(openssl rand -hex 32)"
echo "MASTER_VAULT_KEY_V1=base64:$(openssl rand -base64 32)"
```

Không commit secret, API key, file .env thật hoặc IP LAN cá nhân vào GitHub. Fork GitHub hiện public. Không đổi secret khi cập nhật: đặc biệt MASTER_VAULT_KEY_V1 cần để giải mã API key đã lưu. Dùng mật khẩu hex để tránh lỗi ký tự đặc biệt trong DATABASE_URL.

## 3. Portainer → Stacks → Add stack → Repository

| Trường | Giá trị |
|---|---|
| Name | flowsint |
| Repository URL | https://github.com/hoangthang0106/flowsint |
| Repository reference | refs/heads/main |
| Compose path | docker-compose.portainer.yml |
| Authentication | Tắt nếu dùng fork public; bật với token read-only nếu dùng repository private |
| Automatic updates | Tắt trong lần cài đầu tiên |

Thêm Environment variables trong Portainer (thay giá trị mô tả bằng giá trị thật, không có dấu ngoặc):

| Name | Value |
|---|---|
| FLOWSINT_BIND_IP | IP LAN tĩnh của Docker host |
| FLOWSINT_PORT | 18905 (hoặc port trống đã kiểm tra) |
| FLOWSINT_DATA_DIR | đường dẫn tuyệt đối vừa tạo, ví dụ HDD/flowsint |
| POSTGRES_PASSWORD | giá trị đã tạo |
| NEO4J_PASSWORD | giá trị đã tạo |
| AUTH_SECRET | giá trị đã tạo |
| MASTER_VAULT_KEY_V1 | giá trị base64: đã tạo |
| FLOWSINT_ALLOW_REGISTRATION | 1 |
| FLOWSINT_VERSION | 1.2.14 (tùy chọn, mặc định có sẵn) |

Deploy the stack. Kiểm tra các dịch vụ đều running/healthy (init-secrets Exited 0 là bình thường); Neo4j cần thời gian khởi tạo, tải APOC và migrations. Nếu image pull thất bại, kiểm tra tag/package trên GHCR; không hạ cấp xuống bản cũ có lỗ hổng. Không cần make, build hoặc clone thủ công trên server.

## 4. Đăng nhập và giới hạn truy cập

Mở `http://IP-DOCKER:18905/register` (hoặc port đã chọn), đăng ký tài khoản rồi login.
Sau khi tạo tài khoản cần thiết, đổi FLOWSINT_ALLOW_REGISTRATION thành 0 trong Stack và redeploy để nginx chặn endpoint đăng ký thông thường.
Không NAT/forward port qua router; giới hạn firewall/VLAN tới máy quản trị hoặc mạng LAN tin cậy (lưu ý Docker published ports có thể đi vòng một số cấu hình UFW). HTTP LAN không mã hóa; không sử dụng từ mạng không tin cậy. Nếu cần HTTPS, cấu hình reverse proxy, hostname allowlist và giới hạn bind/access riêng, không mở Internet trực tiếp.

## 5. Port và dữ liệu

Chỉ web công bố ra IP LAN. Port mặc định 18905:18905 (Nginx thực sự lắng nghe 18905). API 5001, PostgreSQL 5432, Redis 6379, Neo4j 7474/7687 chỉ trong Docker; không xung đột port host GLPI, Redis… Không tạo bridge riêng; dùng một IP Docker trên bridge sẵn có qua gateway, database và API chỉ listen loopback, API/worker cần Internet cho tra cứu công khai. SSRF_ALLOWED_PRIVATE_HOSTS để trống. Celery giảm concurrency từ 10 xuống 4. Log container xoay vòng 10 MB × 3 file. Đường dẫn dữ liệu PostgreSQL, Redis, Neo4j gắn HDD, không sử dụng volume mặc định trên SSD.

**Giới hạn bảo mật:** Không gắn /var/run/docker.sock vì read-only mount vẫn có thể cho phép gọi API đặc quyền Docker. Enricher dùng DNS/WHOIS/Python/API có thể hoạt động nhưng những enricher cần chạy container khác (ví dụ Subfinder) sẽ không hoạt động hoặc báo không kết nối được daemon. Một số enrichers cần API key và Internet. Không cấp quyền socket host để khắc phục; nếu cần đầy đủ Docker-based enrichers, cân nhắc môi trường Docker riêng trong VM cô lập chỉ dành cho Flowsint. Không coi bản cấu hình này là kiểm toán mã nguồn.

## 6. Bảo trì

Snapshot/backup dữ liệu PostgreSQL, Neo4j và Redis nhất quán trước khi nâng cấp (dừng stack trước khi sao chép nguyên thư mục dữ liệu; không dùng bản copy nóng làm backup duy nhất). Lưu an toàn các secret riêng. Dữ liệu trên HDD không thay thế backup. Thay FLOWSINT_VERSION sau khi xem release note, kiểm tra namespace/tag image, rồi Pull and redeploy trong Portainer; không xóa thư mục HDD, giữ nguyên secret. Khi gateway bị recreate, redeploy toàn stack để các container chia sẻ lại network namespace đúng.

Đã kiểm tra cấu trúc YAML và logic sinh cấu hình Nginx từ nginx.conf của release 1.2.14, chưa chạy thử Docker trên host thật. Cần xác nhận port, đường dẫn mount và quyền ghi tại host. Dùng cho nghiên cứu hợp pháp, được phép, không thu thập trái phép dữ liệu cá nhân.
