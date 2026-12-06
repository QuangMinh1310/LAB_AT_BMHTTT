# LAB 4 — Trao đổi khóa Diffie-Hellman và TCP Socket

## Thông tin sinh viên

| Mục | Nội dung |
|---|---|
| **Họ và tên** | Nguyễn Quang Minh |
| **MSSV** | 1150080105 |
| **Tên lab** | LAB 4 — Diffie-Hellman và TCP Socket |
| **Công nghệ** | Java Swing (Maven), NetBeans Form Designer, TCP Socket, SQL Server JDBC |
| **Package** | `week_04` |

## Mục tiêu bài thực hành

Hiểu nguyên lý trao đổi khóa **Diffie-Hellman (DH)**: hai bên chỉ công bố khóa công khai nhưng vẫn tính được **cùng một bí mật chung**, sau đó dẫn xuất thành khóa đối xứng để mã hóa dữ liệu (DES minh họa, AES-GCM cho kênh socket), kết hợp ghi nhận lịch sử trên **Microsoft SQL Server**.

Sau lab có khả năng:

1. Tạo cặp khóa DH 2048 bit; bên thứ hai dùng **cùng tham số p, g**.
2. Trao đổi khóa công khai qua tệp (`data_lab4/A.pub`, `B.pub`), khóa riêng chỉ nằm trong bộ nhớ.
3. Tính bí mật chung, so sánh **vân tay SHA-256** giữa hai bên.
4. Dẫn xuất khóa DES 8 byte, mã hóa / giải mã DES-CBC trên form **DESCS**.
5. Bắt tay DH qua **TCP Socket** rồi gửi thông điệp mã hóa **AES-GCM** (bản dòng lệnh và Swing).
6. Chạy server ở luồng nền để giao diện không bị treo.
7. JDBC SQL Server: lưu / xem lịch sử thao tác (`dbo.EventHistory`).

## Phiên bản môi trường

| Thành phần | Phiên bản |
|---|---|
| Hệ điều hành | Windows 10/11 |
| JDK | JDK 17 trở lên (`maven.compiler.release=17`) |
| IDE | Apache NetBeans 17+ |
| Build tool | Apache Maven 3.8+ |
| CSDL | Microsoft SQL Server (database `LAB4_DHSocket`) |
| JDBC | `mssql-jdbc` 12.8.1.jre11 |
| Mạng | TCP, cổng mặc định `12345`, host `127.0.0.1` |
| Encoding | UTF-8 |

## Nguyên lý & thiết kế

### Diffie-Hellman

- Alice: `KeyPairGenerator("DH").initialize(2048)` → ghi `A = g^a mod p` ra `data_lab4/A.pub` (Base64 X.509).
- Bob: đọc `A.pub`, khởi tạo bằng `((DHPublicKey) A).getParams()` (cùng p, g) → ghi `B = g^b mod p` ra `data_lab4/B.pub`.
- Alice tính `B^a mod p`, Bob tính `A^b mod p` → **giống nhau** (`KeyAgreement("DH")`).

### Dẫn xuất khóa

| Mục đích | Công thức | Độ dài |
|---|---|---|
| Vân tay so sánh | 16 ký tự HEX đầu của `SHA-256(secret)` | 8 byte |
| Khóa DES (DESCS) | `SHA-256("LAB4-DES" ‖ secret)[0..8]` | 8 byte (16 HEX) |
| Khóa AES (socket) | `SHA-256("LAB4-AES" ‖ secret)[0..16]` | 16 byte (AES-128) |

- DES: `DES/CBC/PKCS5Padding`, bản mã = `Base64(IV 8 byte ‖ dữ liệu)`.
- AES: `AES/GCM/NoPadding`, bản mã = `Base64(IV 12 byte ‖ dữ liệu ‖ tag 16 byte)`.

### Giao thức socket (`SocketProtocol`)

1. Server gửi khóa công khai DH (Base64, `writeUTF`).
2. Client tạo cặp khóa cùng p, g, gửi khóa công khai của mình.
3. Hai bên tự tính bí mật chung → khóa AES (timeout bắt tay 15 giây).
4. Mọi thông điệp sau đó mã hóa AES-GCM (tối đa ~16 000 byte / thông điệp).

## Cách dựng môi trường

### 1. Cài đặt

1. Cài **JDK 17+**, thiết lập `JAVA_HOME`.
2. Cài **Apache NetBeans** (khuyến nghị vì dùng file `.form`).
3. Cài **Apache Maven** (hoặc dùng Maven kèm NetBeans).
4. Cài **SQL Server** + SSMS (để làm phần lịch sử).

### 2. Tạo database (phần lịch sử)

```sql
CREATE DATABASE LAB4_DHSocket;
GO
USE LAB4_DHSocket;
GO
CREATE TABLE dbo.EventHistory (
    id            BIGINT IDENTITY(1,1) PRIMARY KEY,
    event_time    DATETIME2 NOT NULL DEFAULT SYSDATETIME(),
    actor         NVARCHAR(30)  NOT NULL,   -- Alice, Bob, DESCS, Server, Client
    action_name   NVARCHAR(100) NOT NULL,   -- GENERATE_KEY, MAKE_SECRET, ENCRYPT, SEND...
    result_status NVARCHAR(10)  NOT NULL
        CHECK (result_status IN ('SUCCESS','FAIL'))
);
```

> Bảng **không** lưu bản rõ, khóa riêng hay bí mật chung.

### 3. Mở project

1. Giải nén / mở thư mục `LAB4_DHSocket`.
2. NetBeans: **File → Open Project** → chọn thư mục có `pom.xml`.
3. Đợi Maven resolve `mssql-jdbc`.

### 4. Build & chạy

**Run Project (F6)** mở `frm_Menu`, từ đó mở các form:

| Form | Cách chạy |
|---|---|
| `frm_Alice` | Alice's Key Generate → (đợi Bob Generate) Bob's Key Display → Make Secret Key → Encrypt Secret Key (lưu `A.txt`) |
| `frm_Bob` | Bob's Key Generate (đọc `A.pub`) → Alice's Key Display → Make Secret Key → Encrypt Secret Key (lưu `B.txt`) |
| `frm_DESCS` | Open Alice's Key / Open Bob's Key → Encrypt / Decrypt; Save to File / Open File |
| `frm_socket_Server` | Nhập Port → Start (chạy trước) → Stop |
| `frm_socket_Client` | Nhập IP/Port → Connect → nhập thông điệp → Send to Server → Disconnect |
| `frm_KetNoiSQL` | Nhập server/port/db/user/password → Test Connection |
| `frm_LichSu` | Tải lại để xem `dbo.EventHistory` |

**Socket dòng lệnh (Bài 4.2 CLI):**

- Chuột phải `socket_Server.java` → **Run File** (chạy trước).
- Chuột phải `socket_Client.java` → **Run File**, gõ thông điệp, `exit` để thoát.

**Maven (tùy chọn):**

```bash
cd LAB4_DHSocket
mvn -q compile
mvn -q exec:java                                   # frm_Menu
mvn -q exec:java -Dexec.mainClass="week_04.socket_Server"
mvn -q exec:java -Dexec.mainClass="week_04.socket_Client"
```

> Thư mục `data_lab4/` được tạo tương đối theo thư mục làm việc (thư mục project khi chạy từ NetBeans).

## Các tình huống đã thực hiện & kết quả

### Bài 4.1 — Trao đổi khóa Alice / Bob

| Tình huống | Kỳ vọng | Kết quả |
|---|---|---|
| Alice Generate → Bob Generate (đọc `A.pub`) | Tạo `A.pub`, `B.pub`; Bob dùng cùng p, g | **PASS** |
| Hai bên Display + Make Secret Key | Bí mật chung 256 byte; vân tay **giống nhau** (`575E2EB13BEF0026`) | **PASS** |
| Encrypt Secret Key hai bên | `A.txt` = `B.txt` = `CDCD2AB8EFFBDC7A` | **PASS** |
| Make Secret Key khi chưa Generate/Display | Thông báo yêu cầu làm đúng thứ tự | **PASS** |

### Bài 4.1 — DESCS

| Tình huống | Kỳ vọng | Kết quả |
|---|---|---|
| Encrypt `HELLO DIFFIE-HELLMAN - LAB 4` bằng khóa Alice | Bản mã Base64 (IV ngẫu nhiên) | **PASS** |
| Decrypt bằng khóa Bob | Khôi phục đúng bản rõ | **PASS** |
| Khóa sai / bản mã bị sửa | Báo "Giải mã thất bại" | **PASS** |

### Bài 4.2 — Socket

| Tình huống | Kỳ vọng | Kết quả |
|---|---|---|
| CLI: gửi `HELLO SOCKET`, `LAB4 DH + AES-GCM`, `exit` | Server in ciphertext + plaintext đúng; vân tay AES khớp hai bên | **PASS** |
| Swing: Start 12345 → Connect → gửi `Xin chào Server - LAB 4`, `HELLO AES-GCM` | Server log nhận & giải mã đúng; client chỉ thấy ciphertext | **PASS** |
| Client Disconnect | Server báo "Client đã ngắt kết nối", chờ client mới | **PASS** |
| Connect khi server chưa Start | Báo lỗi "Server đã Start chưa?" | **PASS** |

### Tích hợp SQL Server

| Tình huống | Kỳ vọng | Kết quả |
|---|---|---|
| `frm_KetNoiSQL` Test Connection | Kết nối DB `LAB4_DHSocket` | **PASS** |
| Các thao tác Generate / Secret / Encrypt / Send... | Ghi `dbo.EventHistory` (actor, action_name, result_status) | **PASS** |
| `frm_LichSu` | Xem 50 dòng mới nhất | **PASS** |

## Minh chứng ảnh

Ảnh chụp nằm trong `screenshots/LAB4/` (01_Menu … 10_LichSu) và trong báo cáo `BaoCao_LAB4.docx`.

## Lỗi gặp phải và cách khắc phục

| Lỗi | Nguyên nhân | Cách khắc phục |
|---|---|---|
| "Chưa có tệp A.pub / B.pub" | Bên kia chưa bấm Generate | Alice Generate trước, rồi Bob Generate |
| Vân tay hai bên khác nhau | Một bên Generate lại sau khi đã Display | Làm lại đúng thứ tự, Display lại khóa mới |
| "Khóa DES phải 8 byte = 16 ký tự HEX" | Ô Key trống / sai | Bấm Open Alice's Key / Open Bob's Key |
| Server Start nhưng không nhận client | Cờ `running` chưa bật trước khi chạy luồng `accept()` | Đặt `running = true` trong `ServerWorker.start()` |
| Giao diện server bị treo | `accept()` chạy trên luồng EDT | Chạy server ở luồng nền (`ServerWorker`), cập nhật log bằng `SwingUtilities.invokeLater` |
| `Connection refused` | Server chưa Start / sai cổng | Start server trước, cùng cổng 12345 |
| `No suitable driver` / lỗi SQL | Thiếu JDBC hoặc sai chuỗi kết nối | `mvn compile` để tải `mssql-jdbc`; `trustServerCertificate=true` |

## Lưu ý bảo mật

- Chỉ dùng **khóa thử nghiệm**; khóa riêng DH không ghi ra tệp.
- DH thuần **không xác thực** → có thể bị MITM; thực tế cần ký khóa công khai (RSA/ECDSA, chứng chỉ).
- DES (56 bit) chỉ để minh họa; kênh socket dùng AES-GCM (bí mật + toàn vẹn).
- Không nộp / chụp ảnh lộ mật khẩu SQL.

## Cấu trúc thư mục (rút gọn)

```
LAB4_DHSocket/
├── pom.xml
├── README.md
├── BaoCao_LAB4.docx
├── screenshots/LAB4/*.png
└── src/main/java/week_04/
    ├── CryptoUtil.java            # DH, dẫn xuất khóa, DES-CBC, AES-GCM
    ├── LocalExchange.java         # trao đổi qua data_lab4 (A.pub, B.pub, A.txt, B.txt)
    ├── frm_Alice / frm_Bob        # Bài 4.1
    ├── frm_DESCS                  # Bài 4.1 - DES với khóa DH
    ├── SocketProtocol.java        # bắt tay DH + kênh AES-GCM
    ├── socket_Server / socket_Client      # Bài 4.2 CLI
    ├── ServerWorker.java          # server luồng nền
    ├── frm_socket_Server / frm_socket_Client  # Bài 4.2 Swing
    ├── DbConfig / HistoryDao      # SQL Server
    ├── frm_KetNoiSQL / frm_LichSu
    ├── FileTextIO.java
    └── frm_Menu                   # menu chính (exec.mainClass)
```

## Kết luận

Đã hoàn thành Lab 4: trao đổi khóa Diffie-Hellman giữa Alice và Bob cho cùng bí mật chung, dẫn xuất khóa DES dùng trong DESCS, kênh TCP Socket bắt tay DH + AES-GCM (CLI và Swing), kết nối SQL Server và lịch sử thao tác. Chỉ dùng khóa thử nghiệm; không nộp khóa riêng / mật khẩu thật.
