# BÀI TẬP LỚN – LẬP TRÌNH WEB

## BTL_Web_PhanVanHai_K235480106020

| Thông tin | Nội dung |
|---|---|
| Họ và tên | Phan Văn Hải |
| Mã sinh viên | K235480106020 |
| Lớp | K59.KTP |
| Học phần | Lập trình Web |
| Tên miền | hfanweb.id.vn |

---

## 0. Tổng quan hệ thống và quy hoạch

### 0.1. Sơ đồ kiến trúc

```text
Người dùng (Internet)
        │  HTTPS
        ▼
   Cloudflare (DNS + SSL)
        │  Cloudflare Tunnel (kết nối chủ động từ trong ra)
        ▼
┌────────────────────── Máy ảo Ubuntu Server (VMware) ──────────────────────┐
│  Docker Compose – project: btl_web_k235480106020                          │
│                                                                           │
│  [cloudflared] ──► [nginx :80] ──┬─ web1.hfanweb.id.vn ─► /var/www/web1   │
│                                  ├─ web2.hfanweb.id.vn ─► /var/www/web2   │
│                                  └─ bt2.hfanweb.id.vn  ─► /var/www/bt2    │
│                                          │                                │
│                                          └─ location /api/ ─► [nodered]   │
│                                                                           │
│  [mariadb :3306] ◄──── [phpmyadmin :80]                                   │
└───────────────────────────────────────────────────────────────────────────┘
```

### 0.2. Bảng quy hoạch tên miền

| Tên miền phụ (sub-domain) | Mục đích | Dịch vụ xử lý |
|---|---|---|
| `web1.hfanweb.id.vn` | Website số 1 (Bài tập 1) | Nginx – thư mục `sites/web1` |
| `web2.hfanweb.id.vn` | Website số 2 (Bài tập 1) | Nginx – thư mục `sites/web2` |
| `bt2.hfanweb.id.vn` | Website + API (Bài tập 2) | Nginx – thư mục `sites/bt2` + proxy `/api/` tới Node-RED |

### 0.3. Bảng quy hoạch cổng (port)

| Dịch vụ | Cổng trong container | Cổng trên máy ảo | Ghi chú |
|---|---|---|---|
| nginx | 80 | 80 | Web server / Reverse proxy |
| nodered | 1880 | 1880 | Giao diện Node-RED (chỉ truy cập nội bộ) |
| mariadb | 3306 | không mở | Chỉ dùng trong mạng Docker |
| phpmyadmin | 80 | 8081 | Quản trị CSDL (chỉ truy cập nội bộ) |
| cloudflared | – | – | Kết nối ra Cloudflare, không cần mở cổng |


---

# BÀI TẬP 1: Xây dựng hạ tầng máy chủ và triển khai đa tên miền

## Bước 1. Chuẩn bị VMware và file ISO Ubuntu Server

### 1.1. Cài đặt VMware Workstation trên máy thật (Windows)

Tải VMware Workstation Pro từ trang chủ Broadcom (bản dùng cho cá nhân miễn phí), chạy file cài đặt và chọn **Next** qua các bước.

<img width="1916" height="1078" alt="image" src="https://github.com/user-attachments/assets/c9d86671-e608-43e3-91fb-b59abdb266b2" />

**Trang cài đặt VMware Workstation**


<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/8ee29985-8667-46cb-a566-8dbe31db5a13" />

**Giao diện chính của VMware Workstation sau khi mở**

### 1.2. Tải file ISO Ubuntu Server 24.04 LTS

Truy cập `https://ubuntu.com/download/server`, tải file `ubuntu-24.04.x-live-server-amd64.iso`.

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/50d16204-f825-456d-b51c-b991bb921c73" />

**Trang tải Ubuntu Server trên trình duyệt**


---

## Bước 2. Tạo máy ảo trên VMware

Quy hoạch cấu hình máy ảo:

| Thông số | Giá trị |
|---|---|
| Tên máy ảo | Ubuntu_K235480106020_PhanVanHai |
| Hệ điều hành | Ubuntu 64-bit |
| CPU | 2 nhân |
| RAM | 4 GB |
| Ổ đĩa | 40 GB |
| Mạng | NAT |

### 2.1. Bắt đầu tạo máy ảo mới

Mở VMware → **File → New Virtual Machine** (hoặc `Ctrl + N`).

**Chọn tạo máy ảo mới (New Virtual Machine)**

Chọn **Typical (recommended)** → **Next**.

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/a90a4adc-2bb3-4405-8c7a-21faf5453c2e" />

**Chọn kiểu cấu hình Typical**

### 2.2. Chọn file ISO cài đặt

Chọn **Installer disc image file (iso)** → **Browse** → chọn file ISO Ubuntu Server đã tải → **Next**.

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/3f62b2cc-51bc-4278-9da8-e6006b557ec7" />

**Chọn file ISO Ubuntu Server**

### 2.3. Chọn hệ điều hành khách

Guest operating system chọn **Linux**, Version chọn **Ubuntu 64-bit** → **Next**.


### 2.4. Đặt tên máy ảo

Virtual machine name: `Ubuntu_K235480106020_PhanVanHai`, chọn thư mục lưu máy ảo → **Next**.

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/2fd76a3c-f969-4364-859a-9a02a1854e2b" />

**Đặt tên máy ảo**

### 2.5. Cấu hình dung lượng ổ đĩa

Maximum disk size: `40 GB`, chọn **Store virtual disk as a single file** → **Next**.

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/323ee0d6-787b-48f2-944f-12b86e15a2a6" />

**Cấu hình dung lượng ổ đĩa**

### 2.6. Tùy chỉnh phần cứng

Chọn **Customize Hardware...** để chỉnh:

- Memory: `4096 MB`.

- Processors: `2` nhân. Có thể bật **Virtualize Intel VT-x/EPT or AMD-V/RVI**.

- Network Adapter: **NAT**.

Bấm **Close** → **Finish** để hoàn tất.

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/9c4a3757-2a0a-47af-bef2-942c37099ee5" />

**Tổng hợp cấu hình máy ảo trước khi hoàn tất**


<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/9712ab68-b17a-44d3-b053-5100493e3e6e" />

**Máy ảo đã được tạo trong danh sách VMware**

---

## Bước 3. Cài đặt Ubuntu Server

Bấm **Power on this virtual machine** để khởi động máy ảo.

<img width="1891" height="1078" alt="image" src="https://github.com/user-attachments/assets/05037b6e-75cc-4ff5-85b3-1f33b705be8a" />

**Khởi động máy ảo lần đầu**

### 3.1. Chọn ngôn ngữ

Chọn **English** → Enter.

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/951b5159-4573-47e9-a81d-39b87e0a1385" />

**Chọn ngôn ngữ cài đặt**

### 3.2. Cấu hình bàn phím

Giữ mặc định **English (US)** → **Done**.

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/b6ed95cf-7398-4560-9adc-4d74cd520eaa" />

**Chọn kiểu bàn phím**

### 3.3. Chọn kiểu cài đặt

Chọn **Ubuntu Server** → **Done**.

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/67dd4cb8-7d62-4675-8529-3e7a7eefbb4e" />

**Chọn kiểu cài đặt Ubuntu Server**

### 3.4. Cấu hình mạng

Giữ mặc định (DHCP), ghi lại địa chỉ IP được cấp → **Done**.


<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/8fc50a82-ccad-4a35-9def-6d11a6e4fc53" />

**Cấu hình mạng và địa chỉ IP được cấp**

### 3.5. Proxy và Mirror

Để trống ô Proxy → **Done**. Giữ mirror mặc định → **Done**.



<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/4b572fc9-1fbf-48bc-9e72-37008e69c8df" />

**Cấu hình Mirror**

### 3.6. Cấu hình ổ đĩa

Chọn **Use an entire disk** → **Done** → xem lại **Storage configuration** → **Done** → xác nhận **Continue**.

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/86344121-3cc4-4f17-aa61-f5a9359d1218" />

**Chọn sử dụng toàn bộ ổ đĩa**

### 3.7. Tạo tài khoản

| Mục | Giá trị gợi ý |
|---|---|
| Your name | Phan Van Hai |
| Your server's name | ubuntu-k235480106020 |
| Pick a username | hai |
| Password | (đặt mật khẩu của bạn) |

<img width="1916" height="1078" alt="image" src="https://github.com/user-attachments/assets/997c5545-709c-465e-9ffc-791adfd34f65" />

**Khai báo thông tin tài khoản và tên máy chủ**

### 3.8. Bỏ qua Ubuntu Pro

Chọn **Skip for now** → **Continue**.

### 3.9. Cài OpenSSH Server

Tích chọn **Install OpenSSH server** (dùng phím Space) → **Done**.

<img width="1916" height="1078" alt="image" src="https://github.com/user-attachments/assets/5dc223a7-afdf-42ef-909f-b659657b46d1" />

**Cài đặt OpenSSH Server**

### 3.10. Featured Server Snaps

Không chọn gói nào → **Done**.


### 3.11. Chờ cài đặt và khởi động lại

Chờ quá trình cài đặt, khi xuất hiện **Install complete!** chọn **Reboot Now**. Nếu máy báo gỡ ISO, nhấn Enter.

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/5a89e606-5944-4626-9348-99c20b905871" />

**Quá trình cài đặt hệ thống đang chạy**

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/1ddb89b1-5df3-4b8d-a062-d6e9d7496552" />

**Cài đặt hoàn tất – chọn Reboot Now**

### 3.12. Đăng nhập lần đầu

Đăng nhập bằng tài khoản `hai` vừa tạo.


<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/b5e2f9b2-7ec1-4efb-8592-151b145c7db1" />

**Đăng nhập thành công vào Ubuntu Server**

---

## Bước 4. Cấu hình ban đầu cho Ubuntu

### 4.1. Cập nhật hệ thống

```bash
sudo apt update && sudo apt upgrade -y
```

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/739f0f00-70dd-4478-a044-74df525058ff" />

**Cập nhật hệ thống bằng apt update và upgrade**

### 4.2. Đặt múi giờ Việt Nam

```bash
sudo timedatectl set-timezone Asia/Ho_Chi_Minh
timedatectl
```

### 4.3. Xem địa chỉ IP của máy ảo

```bash
ip a
hostname
```
<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/4a5f878a-873f-4525-b034-dc96004f8c47" />

**Xem địa chỉ IP và hostname của máy ảo**

### 4.4.  Kết nối SSH từ máy thật

Mở PowerShell hoặc Windows Terminal trên máy thật (thay `192.168.x.x` bằng IP máy ảo):

```bash
ssh hai@192.168.48.131
```
<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/f8a533ca-db1e-4552-a8bd-a864c222de43" />

**Kết nối SSH từ máy thật tới máy ảo**


---

## Bước 5. Cài đặt Docker và Docker Compose

### 5.1. Cài các gói phụ trợ và thêm khóa GPG của Docker

```bash
sudo apt update
sudo apt install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/b6237d1f-f2a2-4639-a4da-6e0f9b7b5f0f" />

**Cài gói phụ trợ và thêm khóa GPG của Docker**

### 5.2. Thêm kho lưu trữ (repository) của Docker

```bash
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt update
```


### 5.3. Cài đặt Docker Engine và Docker Compose plugin


```bash
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/e7f406d0-25e3-42d4-aa4a-3919d476ae0e" />

**Cài đặt Docker Engine và Docker Compose**

### 5.4. Cho phép user hiện tại chạy Docker không cần sudo

```bash
sudo usermod -aG docker $USER
newgrp docker
```

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/2a29a73a-f320-4f53-ae97-3ee7ba6aa55d" />

**Thêm user vào nhóm docker**

### 5.5. Kiểm tra cài đặt

```bash
docker --version
docker compose version
sudo systemctl status docker --no-pager
docker run hello-world
```

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/fb4039db-0de0-4b99-90f3-99a699516281" />

**Kiểm tra phiên bản Docker và Docker Compose**


---

## Bước 6. Tạo cấu trúc thư mục dự án

Cấu trúc thư mục cần tạo:

```text
BTL_Web_PhanVanHai_K235480106020/
├── docker-compose.yml
├── README.md
├── images/                   (ảnh minh chứng)
├── nginx/
│   └── conf.d/
│       ├── web1.conf
│       ├── web2.conf
│       └── bt2.conf
├── sites/
│   ├── web1/index.html
│   ├── web2/index.html
│   └── bt2/index.html
├── nodered/
│   └── data/
└── mariadb/
    └── data/
```

### 6.1. Tạo thư mục

```bash
cd ~
mkdir -p BTL_Web_PhanVanHai_K235480106020
cd BTL_Web_PhanVanHai_K235480106020

mkdir -p nginx/conf.d
mkdir -p sites/web1 sites/web2 sites/bt2
mkdir -p nodered/data mariadb/data images

sudo chown -R 1000:1000 nodered/data
```

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/01e385a8-abbb-41e9-aa45-fdc42492829a" />

**Tạo thư mục gốc và các thư mục con của dự án**

### 6.2. Kiểm tra cấu trúc

```bash
sudo apt install -y tree
tree -L 3
```

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/960931d1-00d2-43e3-930d-3248dcff82c4" />

**Cấu trúc thư mục dự án sau khi tạo**

---

## Bước 7. Thêm tên miền vào Cloudflare

### 7.1. Đăng nhập Cloudflare

Truy cập `https://dash.cloudflare.com` và đăng nhập tài khoản.

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/480fd966-539e-4f60-9f07-ac034290270c" />

**Trang quản trị Cloudflare sau khi đăng nhập**

### 7.2. Thêm tên miền hfanweb.id.vn

Chọn **Add a domain / Onboard a domain** → nhập `hfanweb.id.vn` → chọn gói **Free**.


<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/38a11ee8-c78e-4095-a4ad-07d088bc2e46" />

**Nhập tên miền hfanweb.id.vn vào Cloudflare**


### 7.3. Lấy Nameserver của Cloudflare

Cloudflare hiển thị 2 nameserver (dạng `xxx.ns.cloudflare.com`). Ghi lại 2 nameserver này.


### 7.4. Đổi Nameserver tại nhà cung cấp tên miền

Đăng nhập trang quản lý tên miền nơi mua `hfanweb.id.vn`, thay Nameserver cũ bằng 2 nameserver của Cloudflare.



### 7.5. Chờ tên miền ở trạng thái Active

Quay lại Cloudflare, bấm **Check nameservers now**. Khi trạng thái là **Active** là hoàn tất (có thể mất từ vài phút đến vài giờ).

<img width="1917" height="1077" alt="image" src="https://github.com/user-attachments/assets/e0e71856-6cd0-4c10-97b3-4f1001bfb90b" />

**Tên miền hfanweb.id.vn ở trạng thái Active trên Cloudflare**

---

## Bước 8. Tạo Cloudflare Tunnel và lấy Token

### 8.1. Vào Zero Trust

Trong Cloudflare Dashboard, chọn **Zero Trust** ở thanh bên (nếu được hỏi, đặt tên Team và chọn gói **Free**; có thể phải thêm phương thức thanh toán nhưng không bị tính phí ở gói Free).


### 8.2. Tạo Tunnel

Vào **Networks → Tunnels**.



### 8.3. Đặt tên Tunnel

Tên tunnel: `tunnel-k235480106020` → **Save tunnel**.

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/2b07c5c1-05c3-4444-ac0c-14f6cfd1e78e" />

**Đặt tên cho tunnel**

### 8.4. Lấy Token

Ở bước cài đặt connector, chọn môi trường **Docker**. 

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/df10889a-fc75-4c09-a917-d2cc123ecfc6" />


### 8.5. Khai báo Public Hostname

Bấm **Next** để sang bước **Public Hostname / Published application routes**. Thêm lần lượt 3 hostname:

| Subdomain | Domain | Service Type | URL |
|---|---|---|---|
| web1 | hfanweb.id.vn | HTTP | nginx:80 |
| web2 | hfanweb.id.vn | HTTP | nginx:80 |
| bt2 | hfanweb.id.vn | HTTP | nginx:80 |

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/230b016e-8f30-4cd3-84dc-2615a5e06b75" />

**Thêm Public Hostname cho web1**

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/1d8bf784-db05-4f06-8259-e5cd9d42a6c0" />

**Thêm Public Hostname cho web2**

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/88f25be8-88f3-4052-9079-9a397a344eb8" />

**Thêm Public Hostname cho bt2**

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/cf863212-573d-4fd3-9e9f-0a46bca74ace" />

**Danh sách Public Hostname của tunnel sau khi lưu**



### 8.6. Kiểm tra bản ghi DNS được tạo tự động

Vào **Cloudflare Dashboard → hfanweb.id.vn → DNS → Records**. Cloudflare đã tự tạo 3 bản ghi CNAME `web1`, `web2`, `bt2` trỏ tới `<id-tunnel>.cfargotunnel.com` ở trạng thái Proxied.

---

## Bước 9. Viết file docker-compose.yml

### 9.1. Tạo file docker-compose.yml

```bash
nano docker-compose.yml
```

```yaml
name: btl_web_k235480106020

services:
  nginx:
    image: nginx:alpine
    container_name: nginx_k235480106020
    restart: unless-stopped
    ports:
      - "80:80"
    volumes:
      - ./nginx/conf.d:/etc/nginx/conf.d:ro
      - ./sites:/var/www:ro
    environment:
      - TZ=Asia/Ho_Chi_Minh
    depends_on:
      - nodered

  nodered:
    image: nodered/node-red:latest
    container_name: nodered_k235480106020
    restart: unless-stopped
    ports:
      - "1880:1880"
    environment:
      - TZ=Asia/Ho_Chi_Minh
    volumes:
      - ./nodered/data:/data

  mariadb:
    image: mariadb:11
    container_name: mariadb_k235480106020
    restart: unless-stopped
    environment:
      - MARIADB_ROOT_PASSWORD=Root@K235480106020
      - MARIADB_DATABASE=btl_web
      - MARIADB_USER=hai
      - MARIADB_PASSWORD=Hai@K235480106020
      - TZ=Asia/Ho_Chi_Minh
    volumes:
      - ./mariadb/data:/var/lib/mysql

  phpmyadmin:
    image: phpmyadmin:latest
    container_name: phpmyadmin_k235480106020
    restart: unless-stopped
    ports:
      - "8081:80"
    environment:
      - PMA_HOST=mariadb
      - PMA_PORT=3306
      - TZ=Asia/Ho_Chi_Minh
    depends_on:
      - mariadb

  cloudflared:
    image: cloudflare/cloudflared:latest
    container_name: cloudflared_k235480106020
    restart: unless-stopped
    command: tunnel --no-autoupdate run
    environment:
      - TUNNEL_TOKEN=eyJhIjoiN2FlOTBlNDdjYzQwZTdmZGNhMzE5OTUwZGRhZTk2MGYiLCJ0IjoiN2E5OGY0YzAtYTgwNC00MjJiLTlhOWUtMTFmOTU5YjY3YzhhIiwicyI6Ill6aGtNbU5rWlRBdE5UZzFNeTAwWkdGaExXSm1ZVFV0TXpaak1qVmtaVFEwTTJSbCJ9
    depends_on:
      - nginx
```

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/462dd129-a0ff-4c08-ad96-b9dc9510b007" />


**Nội dung file docker-compose.yml**

### 9.2. Kiểm tra cú pháp file Compose

```bash
docker compose config --quiet && echo "Cu phap hop le"
```

**Kiểm tra cú pháp docker-compose.yml hợp lệ**

---
## Bước 10. Tạo mã nguồn 02 website

Cả 02 website đều hiển thị thông tin sinh viên: Họ tên, MSSV, Lớp, Tên học phần.

### 10.1. Website 1 – `sites/web1/index.html`

```bash
nano sites/web1/index.html
```

```html
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Website 1 - Phan Văn Hải - K235480106020</title>
  <style>
    * { box-sizing: border-box; }
    body {
      margin: 0; font-family: Arial, sans-serif;
      background: linear-gradient(135deg, #1e3c72, #2a5298);
      min-height: 100vh; display: flex; align-items: center; justify-content: center;
      color: #222;
    }
    .card {
      background: #fff; width: 92%; max-width: 640px; padding: 32px;
      border-radius: 14px; box-shadow: 0 10px 30px rgba(0,0,0,.3);
    }
    h1 { margin-top: 0; color: #1e3c72; }
    table { width: 100%; border-collapse: collapse; margin-top: 16px; }
    td { padding: 10px; border-bottom: 1px solid #ddd; }
    td:first-child { font-weight: bold; width: 38%; }
    .badge { display: inline-block; background: #2a5298; color: #fff; padding: 4px 10px; border-radius: 20px; font-size: 13px; }
    footer { margin-top: 20px; font-size: 13px; color: #666; }
  </style>
</head>
<body>
  <div class="card">
    <span class="badge">BÀI TẬP LỚN - WEBSITE SỐ 1</span>
    <h1>Triển khai đa tên miền với Nginx</h1>
    <p>Trang web này chạy trong container Nginx, được công khai ra Internet qua Cloudflare Tunnel.</p>
    <table>
      <tr><td>Họ và tên</td><td>Phan Văn Hải</td></tr>
      <tr><td>Mã sinh viên</td><td>K235480106020</td></tr>
      <tr><td>Lớp</td><td>K59.KTP</td></tr>
      <tr><td>Học phần</td><td>Lập trình Web</td></tr>
      <tr><td>Tên miền</td><td>web1.hfanweb.id.vn</td></tr>
    </table>
    <footer>© 2026 - Phan Văn Hải - K235480106020</footer>
  </div>
</body>
</html>
```

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/4a005eaa-bea5-47c9-9e77-bc04453ec006" />

**Mã nguồn website 1 (index.html)**

### 10.2. Website 2 – `sites/web2/index.html`

Website 2 là trang động nhẹ: có đồng hồ thời gian thực bằng JavaScript và hiển thị thông tin trình duyệt của người truy cập.

```bash
nano sites/web2/index.html
```

```html
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Website 2 - Phan Văn Hải - K235480106020</title>
  <style>
    * { box-sizing: border-box; }
    body {
      margin: 0; font-family: Arial, sans-serif;
      background: linear-gradient(135deg, #134e5e, #71b280);
      min-height: 100vh; display: flex; align-items: center; justify-content: center;
    }
    .card {
      background: #fff; width: 92%; max-width: 640px; padding: 32px;
      border-radius: 14px; box-shadow: 0 10px 30px rgba(0,0,0,.3);
    }
    h1 { margin-top: 0; color: #134e5e; }
    .info p { margin: 8px 0; }
    .clock { font-size: 36px; font-weight: bold; color: #134e5e; margin: 16px 0 4px; }
    .badge { display: inline-block; background: #134e5e; color: #fff; padding: 4px 10px; border-radius: 20px; font-size: 13px; }
    .small { color: #666; font-size: 13px; }
  </style>
</head>
<body>
  <div class="card">
    <span class="badge">BÀI TẬP LỚN - WEBSITE SỐ 2</span>
    <h1>Website thứ hai trên cùng một máy chủ</h1>
    <div class="info">
      <p><b>Họ và tên:</b> Phan Văn Hải</p>
      <p><b>Mã sinh viên:</b> K235480106020</p>
      <p><b>Lớp:</b> K59.KTP</p>
      <p><b>Học phần:</b> Lập trình Web</p>
      <p><b>Tên miền:</b> web2.hfanweb.id.vn</p>
    </div>
    <div class="clock" id="clock">--:--:--</div>
    <div class="small" id="date"></div>
    <p class="small" id="ua"></p>
  </div>

  <script>
    function updateClock() {
      var now = new Date();
      document.getElementById('clock').textContent = now.toLocaleTimeString('vi-VN');
      document.getElementById('date').textContent = now.toLocaleDateString('vi-VN', {
        weekday: 'long', year: 'numeric', month: 'long', day: 'numeric'
      });
    }
    updateClock();
    setInterval(updateClock, 1000);
    document.getElementById('ua').textContent = 'Trình duyệt: ' + navigator.userAgent;
  </script>
</body>
</html>
```

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/43423499-10b8-491a-b6f4-510edc40d887" />

**Mã nguồn website 2 (index.html)**

---

## Bước 11. Cấu hình Nginx Virtual Host

Nginx phân biệt website dựa vào chỉ thị `server_name` (header `Host` của yêu cầu).

### 11.1. Virtual host web1 – `nginx/conf.d/web1.conf`

```bash
nano nginx/conf.d/web1.conf
```

```nginx
server {
    listen 80;
    server_name web1.hfanweb.id.vn;

    root /var/www/web1;
    index index.html;
    charset utf-8;

    access_log /var/log/nginx/web1.access.log;
    error_log  /var/log/nginx/web1.error.log;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

<img width="1916" height="1078" alt="image" src="https://github.com/user-attachments/assets/fcbc30d6-4b0f-4d21-adac-452ab7a14c12" />

**Nội dung file web1.conf**

### 11.2. Virtual host web2 – `nginx/conf.d/web2.conf`

```bash
nano nginx/conf.d/web2.conf
```

```nginx
server {
    listen 80;
    server_name web2.hfanweb.id.vn;

    root /var/www/web2;
    index index.html;
    charset utf-8;

    access_log /var/log/nginx/web2.access.log;
    error_log  /var/log/nginx/web2.error.log;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/33c8558f-7516-4689-8c39-0ff95fc0ab95" />

**Nội dung file web2.conf**

## Bước 12. Khởi chạy hệ thống

### 12.1. Khởi chạy toàn bộ dịch vụ

```bash
cd ~/BTL_Web_PhanVanHai_K235480106020
docker compose up -d
```

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/e5f20119-2df8-424d-b340-db4b761e4be5" />

**Docker Compose tải image và khởi chạy các dịch vụ**

### 12.2. Kiểm tra trạng thái container

```bash
docker compose ps
```

Cả 5 dịch vụ (`nginx`, `nodered`, `mariadb`, `phpmyadmin`, `cloudflared`) phải ở trạng thái `running` (Up).

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/cf5ead07-33d0-44b8-bae1-9db731cdbcf4" />

**Danh sách 5 container đang chạy**

### 12.3. Kiểm tra log cloudflared

```bash
docker compose logs cloudflared --tail 30
```

Dòng log có nội dung `Registered tunnel connection` nghĩa là tunnel đã kết nối thành công.

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/0f946ee6-55ec-4088-b6d3-7425eb497e40" />

**Log cloudflared báo đã kết nối tunnel thành công**

### 12.4. Kiểm tra trạng thái Tunnel trên Cloudflare

Trên Cloudflare Zero Trust → **Tunnels**, trạng thái tunnel chuyển thành **Healthy**.


<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/7e3518fc-3eb2-4ab7-947f-b2504bb3421b" />

**Tunnel ở trạng thái Healthy trên Cloudflare**

### 12.5. Kiểm tra cấu hình Nginx hợp lệ

```bash
docker compose exec nginx nginx -t
```
<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/7c222d16-ac20-4038-af4b-9a75e561150f" />

**Kết quả nginx -t báo cú pháp đúng**

---

## Bước 13. Kiểm tra các dịch vụ nội bộ

Gọi thử từ máy ảo bằng cách giả lập header `Host`:

```bash
curl -H "Host: web1.hfanweb.id.vn" http://localhost
curl -H "Host: web2.hfanweb.id.vn" http://localhost
```

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/ab8be96b-9409-447a-aa71-80caf490809f" />

**Kết quả curl kiểm tra web1 và web2 trên máy ảo**

### 13.1. Kiểm tra phpMyAdmin

Từ trình duyệt máy thật truy cập `http://<IP-máy-ảo>:8081`, đăng nhập bằng user `hai`
<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/c0516dcc-e33e-4c9c-8df8-ca8944e2b7b3" />

**Giao diện đăng nhập phpMyAdmin**


### 13.2. Kiểm tra Node-RED

Truy cập `http://<IP-máy-ảo>:1880`.

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/09de6828-a024-4fc1-a9df-6d9236e003f7" />

**Giao diện Node-RED khởi động thành công**


---

## Bước 14. Kiểm tra 02 website qua tên miền thật


### 14.1. Website 1

Truy cập `https://web1.hfanweb.id.vn`.

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/9279654a-d364-4421-a2a0-94b82e13e328" />

**Website 1 hiển thị qua tên miền web1.hfanweb.id.vn**

### 14.2. Website 2

Truy cập `https://web2.hfanweb.id.vn`.

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/294cdf95-dc6d-4e65-af3a-d6ec2bba4f4b" />

**Website 2 hiển thị qua tên miền web2.hfanweb.id.vn**

### 14.3. Kiểm tra chứng chỉ HTTPS

Bấm vào biểu tượng ổ khóa cạnh thanh địa chỉ để xem kết nối an toàn do Cloudflare cấp.


---

## Tổng kết và bài học kinh nghiệm – Bài tập 1


### Kết quả đạt được

- Dựng được máy chủ Ubuntu Server 24.04 trên VMware.

- Cài đặt thành công Docker và Docker Compose.

- Dùng một file `docker-compose.yml` chạy đồng thời 5 dịch vụ: nginx, nodered, mariadb, phpmyadmin, cloudflared.

- Cấu hình Nginx Virtual Host chạy độc lập 02 website trên 02 tên miền phụ.

- Công khai website ra Internet qua Cloudflare Tunnel, không cần mở cổng trên router và không cần IP tĩnh.

### Các lỗi kỹ thuật đã gặp và cách khắc phục

| STT | Lỗi gặp phải | Nguyên nhân | Cách khắc phục |
|---|---|---|---|
| 1 | `permission denied ... /var/run/docker.sock` | User chưa thuộc nhóm `docker` | `sudo usermod -aG docker $USER` rồi đăng nhập lại hoặc `newgrp docker` |
| 2 | Cloudflare báo lỗi 502 Bad Gateway | Khai báo Service URL là `localhost:80` | Đổi thành `nginx:80` (tên service trong Compose) |
| 3 | Cloudflare báo lỗi 1033 / tunnel Down | Sai hoặc thiếu `TUNNEL_TOKEN`, container cloudflared không chạy | Kiểm tra `.env`, chạy `docker compose logs cloudflared` |
| 4 | Node-RED `EACCES: permission denied, /data` | Thư mục `nodered/data` không thuộc uid 1000 | `sudo chown -R 1000:1000 nodered/data` |
| 5 | Nginx `host not found in upstream "nodered"` | Nginx và Node-RED không cùng mạng hoặc Node-RED chưa chạy | Dùng chung Compose, thêm `depends_on`, chạy lại `docker compose up -d` |
| 6 | Cổng 80 đã bị chiếm | Có dịch vụ khác (Apache) dùng cổng 80 | `sudo ss -tlnp | grep :80`, dừng dịch vụ đó |
| 7 | Tên miền chưa truy cập được sau khi thêm | Nameserver chưa cập nhật xong (DNS propagation) | Chờ trạng thái Active trên Cloudflare |

### Kiến thức rút ra

- Hiểu sự khác nhau giữa ảo hóa (VM) và container; vai trò của Docker Compose trong việc quản lý nhiều dịch vụ bằng một file.

- Hiểu cơ chế Virtual Host của Nginx: phân biệt website dựa vào `server_name` (header Host).

- Hiểu nguyên lý Cloudflare Tunnel: container `cloudflared` chủ động kết nối ra Cloudflare, nên không cần mở cổng vào (inbound) và an toàn hơn so với port forwarding.

- Trong mạng Docker, các container gọi nhau bằng tên service chứ không dùng `localhost`.


---

# BÀI TẬP 2: Xây dựng và tích hợp dịch vụ API

Bài tập 2 kế thừa toàn bộ hạ tầng của Bài tập 1 (Docker, Nginx, Node-RED, Cloudflare Tunnel).

**Endpoint của bài:** `https://bt2.hfanweb.id.vn/api/tacke`

## Bước 1. Truy cập Node-RED

Truy cập giao diện Node-RED tại `http://<IP-máy-ảo>:1880` (chỉ truy cập nội bộ, không công khai editor ra Internet).

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/8857f32a-376f-4f87-9270-038185b4e603" />

**Giao diện soạn thảo flow của Node-RED**

---

## Bước 2. Thiết kế thuật toán và xây dựng flow API

### 2.1. Thiết kế thuật toán xử lý dữ liệu

API `GET /api/tacke` trả về danh sách sinh viên cùng số tiền (money):

- Tham số `min` (tùy chọn): chỉ lấy sinh viên có `money >= min`. Mặc định là 0.

- Tham số `sort` (tùy chọn): `asc` (tăng dần) hoặc `desc` (giảm dần, mặc định).

- Ngoài mảng `dssv`, API trả thêm: `soluong` (số sinh viên), `tong` (tổng tiền), `trungbinh` (tiền trung bình).

- Nếu tham số sai (min không phải số, sort khác asc/desc) thì trả về `ok = 0` kèm mã HTTP 400.

Định dạng JSON phản hồi thành công:

```json
{
  "ok": 1,
  "msg": "thành công",
  "soluong": 6,
  "tong": 8159000,
  "trungbinh": 1359833,
  "dssv": [
    { "name": "Lê Minh Cường", "money": 3100000 },
    { "name": "Nguyễn Văn An", "money": 2200000 }
  ]
}
```

### 2.2. Tạo Flow mới

Trong Node-RED, bấm dấu `+` để thêm Flow mới, nhấp đúp vào tên tab và đặt tên `BTL_API_K235480106020`.

**Tạo tab Flow mới và đặt tên có mã sinh viên**

### 2.3. Thêm node `http in`

Kéo node **http in** từ bảng bên trái vào vùng làm việc, nhấp đúp để cấu hình:

- Method: `GET`

- URL: `/api/tacke`

- Name: `GET /api/tacke`

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/75f21f13-007b-468d-af3c-e48b508d6488" />

**Cấu hình node http in**

### 2.4. Thêm node `function`

Kéo node **function** vào, nhấp đúp để cấu hình:

- Name: `Xu ly danh sach sinh vien`

- Tab **On Message**, dán đoạn mã sau:

```javascript
const sv = [
  { name: 'Phan Văn Hải', money: 1500000 },
  { name: 'Cốp', money: 123000 },
  { name: 'David', money: 456000 },
  { name: 'Nguyễn Văn An', money: 2200000 },
  { name: 'Trần Thị Bình', money: 780000 },
  { name: 'Lê Minh Cường', money: 3100000 }
];

const q = msg.req.query || {};
const min = (q.min === undefined || q.min === '') ? 0 : Number(q.min);
const sort = String(q.sort || 'desc').toLowerCase();

if (isNaN(min) || (sort !== 'asc' && sort !== 'desc')) {
  msg.statusCode = 400;
  msg.payload = {
    ok: 0,
    msg: 'tham số không hợp lệ (min phải là số, sort là asc hoặc desc)',
    dssv: []
  };
  return msg;
}

const dssv = sv
  .filter(s => s.money >= min)
  .sort((a, b) => sort === 'asc' ? a.money - b.money : b.money - a.money);

const tong = dssv.reduce((t, s) => t + s.money, 0);

msg.statusCode = 200;
msg.headers = { 'Content-Type': 'application/json; charset=utf-8' };
msg.payload = {
  ok: 1,
  msg: 'thành công',
  soluong: dssv.length,
  tong: tong,
  trungbinh: dssv.length ? Math.round(tong / dssv.length) : 0,
  dssv: dssv
};
return msg;
```

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/fdc293a7-fdb6-42dd-aecc-af692535070d" />

**Cấu hình node function với mã xử lý dữ liệu**

### 2.4. Thêm node `http response`

Kéo node **http response** vào, để mặc định (Status code và Headers để trống vì đã đặt trong `msg`).

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/ba949cb2-b854-4079-ba29-f7c19b4a6cfd" />

**Cấu hình node http response**

### 2.5. Nối dây và Deploy

Nối `http in` → `function` → `http response`, sau đó bấm nút đỏ **Deploy** ở góc phải trên.

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/3b77a9d8-c7bb-4bb3-a821-cb7cb45d25dd" />

**Flow hoàn chỉnh gồm 3 node đã nối dây**
<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/5ec7e1ca-93d8-410a-ab76-1d8fea986750" />

**Deploy thành công**

---

## Bước 3. Kiểm tra API trực tiếp trên Node-RED

Chạy trên máy ảo (Node-RED đang mở cổng 1880):

```bash
curl http://localhost:1880/api/tacke
curl "http://localhost:1880/api/tacke?min=1000000&sort=asc"
curl "http://localhost:1880/api/tacke?min=abc"
```

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/0b3804ba-11ab-4adf-b851-657ca3f2d1f5" />

**Kết quả gọi API trực tiếp tới Node-RED**


---

## Bước 4. Cấu hình Nginx reverse proxy cho API

Thêm khối `location /api/` vào file `nginx/conf.d/bt2.conf` để chuyển tiếp yêu cầu tới container Node-RED.

```bash
nano nginx/conf.d/bt2.conf
```

Nội dung hoàn chỉnh:

```nginx
server {
    listen 80;
    server_name bt2.hfanweb.id.vn;

    root /var/www/bt2;
    index index.html;
    charset utf-8;

    access_log /var/log/nginx/bt2.access.log;
    error_log  /var/log/nginx/bt2.error.log;

    # Giao diện web tĩnh
    location / {
        try_files $uri $uri/ =404;
    }

    # Reverse proxy: chuyển /api/... sang Node-RED
    location /api/ {
        proxy_pass http://nodered:1880;

        proxy_http_version 1.1;
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $http_x_forwarded_proto;

        proxy_connect_timeout 10s;
        proxy_read_timeout    30s;
    }
}
```
<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/75da2fb2-801f-4c8d-a72e-46b8aeee81d3" />

**Nội dung file bt2.conf có location /api/ và proxy_pass**

Giải thích:

- `location /api/` bắt mọi đường dẫn bắt đầu bằng `/api/`.

- `proxy_pass http://nodered:1880;` (không có phần đường dẫn phía sau) giữ nguyên đường dẫn gốc, nên `/api/tacke` được chuyển thành `http://nodered:1880/api/tacke`.

- Vì trình duyệt gọi API cùng tên miền (`bt2.hfanweb.id.vn`) với trang web nên **không phát sinh lỗi CORS**.

- Vì trang web chạy HTTPS và JavaScript gọi bằng đường dẫn tương đối (`/api/tacke`) nên request cũng đi qua HTTPS, **không gặp lỗi Mixed Content**.

### Kiểm tra và nạp lại cấu hình Nginx

```bash
docker compose exec nginx nginx -t
docker compose exec nginx nginx -s reload
```

<img width="1916" height="1078" alt="image" src="https://github.com/user-attachments/assets/559b21ef-e9f8-45cd-a176-56858ddf89e2" />

**Kiểm tra cú pháp và reload Nginx thành công**

---

## Bước 5. Kiểm tra API qua Nginx

```bash
curl -H "Host: bt2.hfanweb.id.vn" http://localhost/api/tacke
curl -H "Host: bt2.hfanweb.id.vn" "http://localhost/api/tacke?min=500000&sort=asc"
```

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/6f8899c7-246e-4de8-8c42-df03b1025e42" />

**Kết quả gọi API qua Nginx reverse proxy trên máy ảo**

Sau đó mở trình duyệt máy thật truy cập trực tiếp `https://bt2.hfanweb.id.vn/api/tacke`.

<img width="1912" height="1078" alt="image" src="https://github.com/user-attachments/assets/8de870be-d575-434c-9557-f1e61e0c7ae6" />

**Trình duyệt hiển thị JSON của API qua tên miền thật**

---

## Bước 6. Lập trình Frontend gọi API

Ghi đè file `sites/bt2/index.html`:

```bash
nano sites/bt2/index.html
```

```html
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Bài tập 2 - API Node-RED - Phan Văn Hải - K235480106020</title>
  <style>
    * { box-sizing: border-box; }
    body { margin: 0; font-family: Arial, sans-serif; background: #eef2f7; color: #222; }
    header { background: #1e3c72; color: #fff; padding: 20px; }
    header h1 { margin: 0 0 8px; font-size: 22px; }
    header p { margin: 2px 0; font-size: 14px; }
    main { max-width: 900px; margin: 20px auto; padding: 0 16px; }
    .panel { background: #fff; border-radius: 10px; padding: 18px; margin-bottom: 18px; box-shadow: 0 2px 8px rgba(0,0,0,.1); }
    label { margin-right: 8px; font-weight: bold; }
    input, select { padding: 8px; margin-right: 12px; border: 1px solid #bbb; border-radius: 6px; }
    button { padding: 9px 18px; background: #2a5298; color: #fff; border: 0; border-radius: 6px; cursor: pointer; }
    button:hover { background: #1e3c72; }
    table { width: 100%; border-collapse: collapse; margin-top: 12px; }
    th, td { border: 1px solid #ddd; padding: 10px; text-align: left; }
    th { background: #2a5298; color: #fff; }
    td.num { text-align: right; }
    .stats { display: flex; gap: 12px; margin-top: 12px; flex-wrap: wrap; }
    .stat { flex: 1; min-width: 150px; background: #eef2f7; border-radius: 8px; padding: 10px; }
    .stat b { display: block; font-size: 18px; color: #1e3c72; }
    #status { margin-top: 10px; font-weight: bold; }
    .ok { color: #1a7f37; }
    .err { color: #c62828; }
    pre { background: #1e1e1e; color: #9cdcfe; padding: 12px; border-radius: 8px; overflow-x: auto; max-height: 300px; }
  </style>
</head>
<body>
  <header>
    <h1>BÀI TẬP LỚN - BÀI TẬP 2: DỊCH VỤ API VỚI NODE-RED</h1>
    <p>Họ và tên: <b>Phan Văn Hải</b> | MSSV: <b>K235480106020</b></p>
    <p>Lớp: <b>K59.KTP</b> | Học phần: <b>Lập trình Web</b></p>
    <p>Tên miền: bt2.hfanweb.id.vn</p>
  </header>

  <main>
    <section class="panel">
      <label for="min">Tiền tối thiểu (min):</label>
      <input type="number" id="min" placeholder="vd: 500000" min="0">

      <label for="sort">Sắp xếp:</label>
      <select id="sort">
        <option value="desc">Giảm dần</option>
        <option value="asc">Tăng dần</option>
      </select>

      <button id="btnLoad">Gọi API /api/tacke</button>
      <div id="status"></div>

      <div class="stats">
        <div class="stat">Số sinh viên<b id="soluong">-</b></div>
        <div class="stat">Tổng tiền<b id="tong">-</b></div>
        <div class="stat">Trung bình<b id="trungbinh">-</b></div>
      </div>

      <table>
        <thead>
          <tr><th>STT</th><th>Họ tên</th><th>Số tiền (VNĐ)</th></tr>
        </thead>
        <tbody id="tbody">
          <tr><td colspan="3">Chưa có dữ liệu</td></tr>
        </tbody>
      </table>
    </section>

    <section class="panel">
      <h3>JSON trả về từ API</h3>
      <pre id="raw">{}</pre>
    </section>
  </main>

  <script>
    // Đường dẫn tương đối: cùng origin với trang web nên không bị CORS / Mixed Content
    const API_URL = '/api/tacke';

    const $ = (id) => document.getElementById(id);
    const fmt = (n) => Number(n).toLocaleString('vi-VN');

    function setStatus(text, cls) {
      const el = $('status');
      el.textContent = text;
      el.className = cls || '';
    }

    function renderTable(list) {
      const tbody = $('tbody');
      tbody.innerHTML = '';

      if (!list.length) {
        const tr = document.createElement('tr');
        const td = document.createElement('td');
        td.colSpan = 3;
        td.textContent = 'Không có sinh viên nào thỏa điều kiện';
        tr.appendChild(td);
        tbody.appendChild(tr);
        return;
      }

      list.forEach((sv, i) => {
        const tr = document.createElement('tr');

        const tdStt = document.createElement('td');
        tdStt.textContent = i + 1;

        const tdName = document.createElement('td');
        tdName.textContent = sv.name;

        const tdMoney = document.createElement('td');
        tdMoney.className = 'num';
        tdMoney.textContent = fmt(sv.money);

        tr.append(tdStt, tdName, tdMoney);
        tbody.appendChild(tr);
      });
    }

    async function loadData() {
      const params = new URLSearchParams();
      const min = $('min').value.trim();
      if (min !== '') params.set('min', min);
      params.set('sort', $('sort').value);

      setStatus('Đang tải dữ liệu...', '');

      try {
        const res = await fetch(API_URL + '?' + params.toString(), {
          headers: { 'Accept': 'application/json' }
        });
        const data = await res.json();

        $('raw').textContent = JSON.stringify(data, null, 2);

        if (data.ok !== 1) {
          setStatus('Lỗi từ API: ' + data.msg, 'err');
          renderTable([]);
          return;
        }

        setStatus('Kết quả: ' + data.msg + ' (HTTP ' + res.status + ')', 'ok');
        $('soluong').textContent = data.soluong;
        $('tong').textContent = fmt(data.tong);
        $('trungbinh').textContent = fmt(data.trungbinh);
        renderTable(data.dssv);
      } catch (e) {
        setStatus('Không gọi được API: ' + e.message, 'err');
      }
    }

    $('btnLoad').addEventListener('click', loadData);
    loadData(); // tự động tải khi mở trang
  </script>
</body>
</html>
```

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/463a2b8c-31ed-4af3-b7da-904a67a7ad76" />

**Mã nguồn Frontend gọi API bằng fetch**

Không cần khởi động lại container vì thư mục `sites` được mount trực tiếp.

---

## Bước 7. Kiểm tra kết quả qua tên miền thật

### 7.1. Giao diện web gọi API thành công

Truy cập `https://bt2.hfanweb.id.vn` (nhấn `Ctrl + F5` để làm mới bộ nhớ đệm).

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/1813df51-5b6d-4ca7-9f6c-27b1f88f3680" />

**Trang web Bài tập 2 hiển thị danh sách sinh viên từ API**

### 7.2. Thử nghiệm bộ lọc

Nhập `min = 1000000`, chọn **Tăng dần**, bấm **Gọi API**.

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/765c5acf-e741-46c2-8fdc-4ce515e45a44" />

**Kết quả lọc với min = 1000000 và sắp xếp tăng dần**

### 7.3. Thử nghiệm trường hợp lỗi

Nhập một giá trị không hợp lệ bằng cách gọi trực tiếp `https://bt2.hfanweb.id.vn/api/tacke?min=abc`.

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/1f3adabc-b4a7-4097-ac01-d3337e2be9f6" />

**API trả về ok = 0 khi tham số sai**

### 7.4. Chứng minh không có lỗi CORS / Mixed Content

Nhấn `F12` → tab **Console** (không có lỗi đỏ) và tab **Network** (request `tacke` có Status 200, URL bắt đầu bằng `https://`).

### 7.5. Kiểm tra log Nginx và Node-RED

```bash
docker compose logs nginx --tail 20
docker compose logs nodered --tail 20
```

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/7035c752-a501-444f-966d-a67e20530a87" />

**Log Nginx ghi nhận các request tới /api/tacke**

---

## Tổng kết và bài học kinh nghiệm – Bài tập 2


### Kết quả đạt được

- Xây dựng được RESTful API bằng Node-RED với 3 node `http in` → `function` → `http response`.

- API có thuật toán riêng: lọc theo `min`, sắp xếp theo `sort`, tính tổng và trung bình, kiểm tra tham số đầu vào, trả mã HTTP phù hợp.

- Cấu hình Nginx `location /api/` + `proxy_pass` để chuyển yêu cầu tới Node-RED.

- Frontend dùng `fetch` hiển thị dữ liệu JSON dưới dạng bảng và thống kê trực quan.

- Toàn bộ hoạt động công khai qua tên miền thật `bt2.hfanweb.id.vn` bằng HTTPS.

### Các lỗi kỹ thuật đã gặp và cách khắc phục

| STT | Lỗi gặp phải | Nguyên nhân | Cách khắc phục |
|---|---|---|---|
| 1 | Gọi API trả `404 Cannot GET /api/tacke` | Chưa bấm Deploy hoặc sai URL của node `http in` | Kiểm tra URL `/api/tacke`, bấm Deploy |
| 2 | Nginx trả `502 Bad Gateway` ở `/api/` | Node-RED chưa chạy hoặc sai tên host trong `proxy_pass` | Dùng `http://nodered:1880`, kiểm tra `docker compose ps` |
| 3 | Trình duyệt báo lỗi CORS | Frontend gọi API sang domain/cổng khác | Gọi bằng đường dẫn tương đối `/api/tacke` qua cùng domain, để Nginx proxy |
| 4 | Lỗi Mixed Content | Trang HTTPS nhưng gọi API bằng `http://` | Dùng đường dẫn tương đối, không viết cứng `http://IP:1880` |
| 5 | Tiếng Việt bị lỗi font trong JSON/HTML | Thiếu charset | Thêm `charset utf-8;` trong Nginx và `Content-Type: application/json; charset=utf-8` |
| 6 | Web hiển thị dữ liệu cũ | Trình duyệt lưu bộ nhớ đệm | Nhấn `Ctrl + F5` |
| 7 | Node-RED báo `Cannot read properties of undefined (reading 'query')` | Dùng `msg.req.query` khi flow không bắt đầu từ `http in` | Đảm bảo flow bắt đầu từ node `http in` |

### Kiến thức rút ra

- Hiểu mô hình Client – Server và cách một API REST trả dữ liệu JSON.

- Hiểu vai trò của Reverse Proxy: một điểm vào duy nhất (cùng domain) giúp tránh CORS và Mixed Content.

- Biết thiết kế thuật toán xử lý dữ liệu và kiểm tra đầu vào (input validation) ngay tại API.

- Biết dùng `fetch` bất đồng bộ (`async/await`) kết hợp `try/catch` để xử lý lỗi mạng.

- Biết dùng DevTools (F12) để gỡ lỗi Network và Console.

- Không nên công khai giao diện soạn thảo Node-RED ra Internet nếu chưa có xác thực.

---


