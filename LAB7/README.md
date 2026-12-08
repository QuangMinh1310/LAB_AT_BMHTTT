# LAB 7: XÂY DỰNG CHÍNH SÁCH WEB PROTECTION TRÊN MÔ HÌNH pfSense + WEB PROXY

## 1. Thông tin sinh viên

| Thông tin | Nội dung |
|---|---|
| Họ và tên | **Nguyễn Quang Minh** |
| MSSV | **1150080105** |
| Lớp | **11DH_THMT** |
| Tên bài thực hành | **LAB 7: Xây dựng chính sách Web Protection trên mô hình pfSense + Web Proxy** |

## 2. Mục tiêu

- Kế thừa mô hình LAN, DMZ và MGMT từ LAB 6, bổ sung máy chủ Web Proxy chuyên dụng.
- Phân biệt firewall lớp 3/4 và lọc nội dung web lớp 7.
- Ép lưu lượng HTTP/HTTPS của client đi qua proxy, ngăn truy cập web trực tiếp.
- Xây dựng chính sách hard block, warning/temporary bypass và whitelist theo tên miền mô phỏng.
- Tích hợp ClamAV để quét nội dung tải xuống, khảo sát giới hạn dung lượng và tùy chỉnh trang chặn.
- Kiểm thử chính sách theo kịch bản và đối chiếu nhật ký dịch vụ.

## 3. Môi trường thực hành

### 3.1. Phần mềm và phiên bản

| Thành phần | Phiên bản / môi trường |
|---|---|
| VMware Workstation | 26.0.1 (theo thông tin môi trường trước đó) |
| pfSense | CE – chưa xác nhận số phiên bản |
| DC-01 | Windows Server, AD DS và DNS – chưa xác nhận phiên bản |
| DMZ-Web | Windows Server 2022 Standard Evaluation, Nginx 1.30.8 |
| WEB-PROXY | Ubuntu Server 24.04.5 LTS, 2 vCPU, 2 GB RAM, 20 GB disk |
| Squid | 6.14 |
| E2Guardian | 5.3.5 |
| ClamAV | 1.5.4 |
| Client A/B | Windows 11 |

### 3.2. Sơ đồ địa chỉ

| Thiết bị | Vai trò | Địa chỉ |
|---|---|---|
| pfSense-LAB6 | Gateway LAN | `10.6.0.1/24` |
| pfSense-LAB6 | Gateway DMZ | `172.16.6.1/24` |
| pfSense-LAB6 | MGMT | `192.168.56.254` |
| DC-01 | AD/DNS | `10.6.0.10` |
| Client A | Máy trạm | `10.6.0.21` |
| Client B | Máy trạm | `10.6.0.22` |
| WEB-PROXY | E2Guardian/Squid/ClamAV | `10.6.0.30` |
| DMZ-Web | Nginx HTTP | `172.16.6.10` |

- LAN: VMnet3; MGMT: VMnet4; DMZ: mạng riêng kế thừa LAB 6.
- DNS zone: `lab7.test`; AD domain: `lab6.test`.
- WebGUI pfSense: `https://192.168.56.254`.

```text
Client A/B --> E2Guardian 10.6.0.30:8080 --> Squid 127.0.0.1:3128
                     |                          |
                  ClamAV                  pfSense --> DMZ-Web / Internet
```

### 3.3. Website mô phỏng

Tất cả 13 tên miền dưới đây thuộc zone `lab7.test`, trỏ về `172.16.6.10`.

| Hostname (trước .lab7.test) | Chính sách mục tiêu |
|---|---|
| normal, education | Allow / whitelist |
| china, mideast, jobs, blockedgame | Hard block, không bypass |
| weapons, politics, religion, streaming | Warning, bypass tạm 300 giây |
| entertainment, games | Schedule 60 phút (chưa hoàn thành) |
| download | Allow, kiểm tra antivirus và giới hạn dung lượng |

## 4. Cách dựng và khởi chạy môi trường

1. Khởi động pfSense-LAB6, DC-01, DMZ-Web, WEB-PROXY và Client A/B trong VMware.
2. Kiểm tra IP, gateway, mạng ảo và DNS; tạo zone `lab7.test` trên DC-01 với 13 bản ghi A.
3. Trên DMZ-Web, sử dụng Nginx Windows thay IIS; cấu hình 13 virtual host và các tệp 10MB.bin, 100MB.bin, 110MB.bin. Cấu hình nằm tại `C:\LAB7\nginx\conf\lab7.conf`.
4. Trên WEB-PROXY, cài Squid, E2Guardian, ClamAV; Squid chỉ lắng nghe localhost:3128, E2Guardian lắng nghe 10.6.0.30:8080 và chuyển tiếp tới Squid. Tích hợp plugin clamdscan qua socket `/run/clamav/clamd.ctl`.
5. Trên pfSense, tạo alias `LAB7_CLIENTS`, `LAB7_PROXY`, `LAB7_WEB_PORTS` (80,443), `MAIL_PORTS`; đặt rule chặn direct web của client trước các rule cho phép tổng quát, cho phép proxy truy cập web và DNS cần thiết.
6. Trên Client A/B, cấu hình manual proxy `10.6.0.30:8080`.
7. Áp dụng danh sách lọc E2Guardian, cấu hình bypass 300 giây, bật quét nội dung whitelist (`contentscanexceptions = on`). Kiểm tra cú pháp trước khi thay đổi dịch vụ.

### 4.1. Khởi động Nginx trên DMZ-Web

Mở PowerShell Administrator. Kiểm tra IIS đã dừng và Nginx chưa chạy trước khi khởi động:

```powershell
Get-Service W3SVC
Get-Process nginx -ErrorAction SilentlyContinue
cd C:\LAB7\nginx
.\nginx.exe -t -c conf/lab7.conf
# Chỉ chạy dòng sau nếu cú pháp hợp lệ và Nginx chưa chạy
Start-Process .\nginx.exe -ArgumentList "-c conf/lab7.conf" -WorkingDirectory C:\LAB7\nginx
Get-NetTCPConnection -LocalPort 80 -State Listen
curl.exe -I -H "Host: normal.lab7.test" http://172.16.6.10
```

### 4.2. Kiểm tra WEB-PROXY

```bash
systemctl is-active squid e2guardian clamav-daemon clamav-freshclam
sudo ss -lntp
sudo -u e2guardian clamdscan --ping=2:1
sudo squid -k parse
```

### 4.3. Kiểm tra trên Client A/B (CMD)

```cmd
nslookup normal.lab7.test 10.6.0.10
curl.exe -x http://10.6.0.30:8080 -I --max-time 10 http://normal.lab7.test
curl.exe --noproxy "*" -I --max-time 10 http://normal.lab7.test
```

## 5. Các tình huống đã thực hiện và kết quả PASS/FAIL

**Quy ước:** PASS = đã có kết quả kiểm thử phù hợp; PARTIAL = có cấu hình hoặc bằng chứng một phần; SKIP = bỏ qua; FAIL = kiểm thử không đạt. Không tự nhận PASS cho phép thử chưa được xác nhận.

| STT | Kịch bản | Kết quả |
|---|---|---|
| 1 | Baseline | **PASS trên Client A** – proxy HTTP 200, direct timeout; cần log firewall nếu muốn xác nhận chính xác rule chặn |
| 2 | Geo-Sim | **PASS** – china và mideast hard block, không bypass |
| 3 | Job Search | **PASS** – jobs hard block |
| 4 | Warning content | **PASS** – cảnh báo, Acknowledge và bypass 300 giây đã được kiểm thử trước đó |
| 5 | Education | **PASS** – whitelist, truy cập bình thường |
| 6 | Entertainment/Game | **SKIP** – đã tạo Schedule nhưng chưa thực thi chính sách hoàn chỉnh |
| 7 | Streaming | **PASS** – warning và temporary bypass |
| 8 | Specific game | **PASS** – blockedgame hard block |
| 9 | Antivirus | **PARTIAL** – ClamAV hoạt động, EICAR bị Defender xử lý tại nguồn; chưa xác nhận chặn EICAR qua proxy |
| 10 | Size | **PARTIAL** – đã thực hiện phần E.6 và có mục minh chứng trong báo cáo; chưa có log/kết quả byte được xác nhận lại để kết luận strict limit PASS |

### 5.1. Hard block, Warning và Whitelist

- Danh sách chặn: `/etc/e2guardian/lists/bannedsitelist`; hard block kết hợp danh sách `domainsnobypass`.
- Warning: các domain cảnh báo không nằm trong non-bypass list; `bypass = 300` trong `e2guardianf1.conf`.
- Whitelist: `/etc/e2guardian/lists/exceptionsitelist`; normal, education và download được phép, giữ `contentscanexceptions = on`.

### 5.2. Giới hạn tải xuống và trang chặn

- Giới hạn mục tiêu: 104857600 byte (100 MiB), sử dụng `reply_body_max_size` nếu Squid hỗ trợ. Không coi `maxcontentfilecachescansize` là hard limit.
- Kiểm thử GET thực tế trên CMD, không lưu tệp xuống ổ đĩa:

```cmd
curl.exe -x http://10.6.0.30:8080 -o NUL -w "HTTP: %{http_code} - Bytes: %{size_download}\n" --max-time 180 http://download.lab7.test/files/100MB.bin
curl.exe -x http://10.6.0.30:8080 -o NUL -w "HTTP: %{http_code} - Bytes: %{size_download}\n" --max-time 180 http://download.lab7.test/files/110MB.bin
```

- Mục tiêu: 100MB tải đủ, 110MB bị từ chối vì chính sách kích thước.
- E.7: tùy chỉnh HTML template trang chặn với `reportinglevel = 3`; giữ nguyên chức năng lọc và bypass. Báo cáo có mục minh chứng trang chặn tùy chỉnh.
- HTTPS inspection là phần mở rộng, không ghi nhận đã triển khai.

## 6. Lỗi gặp phải và cách khắc phục

| Vấn đề | Nguyên nhân / dấu hiệu | Cách khắc phục |
|---|---|---|
| WEB-PROXY không phân giải Internet | DC-01 không truy cập được DNS forwarder | Dùng forwarder 1.1.1.1 và rule DNS phù hợp trên pfSense |
| E2Guardian chặn cả nội dung sạch | ClamAV không đọc được tệp scan cache; AppArmor từ chối đường dẫn mới | Cấu hình thư mục cache riêng, quyền nhóm clamav và rule AppArmor đọc đúng đường dẫn; giữ AppArmor hoạt động |
| Website trả trang IIS mặc định | Nginx chưa chạy hoặc chạy sai cấu hình | Dừng IIS, kiểm tra và chạy Nginx với `conf/lab7.conf` |
| Nginx không chạy sau reboot | Tác vụ tự khởi động chưa hoạt động ổn định | Khởi động thủ công theo mục 4.1; nguyên nhân task chưa xác định |
| EICAR trả 404 | Windows Defender phát hiện và xử lý tệp tại DMZ-Web | Ghi nhận hạn chế; không tắt Defender; chưa nghiệm thu AV end-to-end |
| Schedule 60 phút chưa hoạt động | Các virtual host cùng IP; ACL time gốc của Squid lặp theo tuần | Đã khảo sát external ACL theo ngày tuyệt đối, rollback khi chưa xác minh helper; bỏ qua E.4 |
| Browser lỗi nhưng không có log E2Guardian | Có thể client chưa đi qua proxy | Kiểm tra proxy, DNS, cổng 8080 và đối chiếu log |

## 7. Bằng chứng thực hành

Ảnh minh chứng được tổng hợp trong tài liệu `Chuẩn bị website mô phỏng tại DMZ.docx`, gồm chuẩn bị DMZ/DNS, chống bypass, danh sách lọc, warning, whitelist, kiểm tra nguồn tải xuống, giới hạn kích thước, trang chặn và các kịch bản 1–5, 7–8, 10.

Các nguồn log cần đối chiếu:

```bash
sudo tail -n 30 /var/log/e2guardian/access.log
sudo tail -n 30 /var/log/squid/access.log
sudo journalctl -u clamav-daemon -n 30 --no-pager
```

Trên pfSense: **Status > System Logs > Firewall**.

> Khi nộp GitHub, đính kèm báo cáo hoặc ảnh trong thư mục `images/` nếu có. Không đưa mật khẩu, SSH private key, CA private key hoặc thông tin xác thực lên repository.

## 8. Kết luận

LAB 7 đã xây dựng mô hình pfSense kết hợp Web Proxy riêng trên Ubuntu, triển khai kiểm soát truy cập web theo hostname, hard block, warning/bypass và whitelist. Kiểm thử cho thấy truy cập qua proxy thành công trong khi truy cập trực tiếp từ Client A bị timeout. ClamAV đã được tích hợp nhưng kiểm thử EICAR end-to-end chưa hoàn tất do mẫu bị Windows Defender xử lý tại nguồn. Schedule 60 phút được bỏ qua; kết quả strict size limit cần đối chiếu thêm trước khi xác nhận PASS. Các hạn chế này được ghi rõ để phản ánh đúng tiến độ thực hành.
