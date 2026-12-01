# LAB 3 — Mã hóa khóa công khai

## Thông tin sinh viên

| Mục | Nội dung |
|---|---|
| **Họ và tên** | Nguyễn Quang Minh |
| **MSSV** | 1150080105 |
| **Tên lab** | LAB 3 — Mã hóa khóa công khai |
| **Công nghệ** | Java Swing (Maven), NetBeans Form Designer, SQL Server JDBC |
| **Package** | `week_03` |

## Mục tiêu bài thực hành

Nắm nguyên lý mật mã khóa công khai và vận dụng **RSA**, **ECC (ECIES)**, hệ mã lai **RSA + AES**, chữ ký số **ECDSA**, kết hợp ghi nhận lịch sử trên **Microsoft SQL Server**.

Sau lab có khả năng:

1. Phân biệt khóa công khai / khóa riêng và vai trò trong mã hóa, giải mã, ký số, xác minh.
2. Tạo RSA 2048/3072 bit; RSA-OAEP + SHA-256; nhận biết giới hạn bản rõ.
3. ECC/ECIES: ECDH → HKDF-SHA256 → AES-256-GCM.
4. Hệ mã lai RSA + AES cho văn bản dài; phát hiện bản mã bị sửa.
5. ECDSA: ký / xác minh; phân biệt xác thực–toàn vẹn với tính bí mật của mã hóa.
6. Giao diện Java Swing trên NetBeans; lưu/nạp khóa thử nghiệm, bảo vệ khóa riêng.
7. JDBC SQL Server: lưu / tra cứu lịch sử Encrypt, Decrypt, Sign, Verify.

## Phiên bản môi trường

| Thành phần | Phiên bản |
|---|---|
| Hệ điều hành | Windows 10/11 |
| JDK | JDK 17 trở lên (`maven.compiler.release=17`) |
| IDE | Apache NetBeans 17+ |
| Build tool | Apache Maven 3.8+ |
| CSDL | Microsoft SQL Server (database `LAB3_MaHoaKhoaCongKhai`) |
| JDBC | `mssql-jdbc` 12.8.1.jre11 |
| Encoding | UTF-8 |

## Cách dựng môi trường

### 1. Cài đặt

1. Cài **JDK 17+**, thiết lập `JAVA_HOME`.
2. Cài **Apache NetBeans** (khuyến nghị vì dùng file `.form`).
3. Cài **Apache Maven** (hoặc dùng Maven kèm NetBeans).
4. Cài **SQL Server** + SSMS (để làm phần lịch sử).

### 2. Tạo database (phần lịch sử)

Trong SSMS, tạo database `LAB3_MaHoaKhoaCongKhai` và bảng lịch sử (ví dụ):

```sql
CREATE DATABASE LAB3_MaHoaKhoaCongKhai;
GO
USE LAB3_MaHoaKhoaCongKhai;
GO
CREATE TABLE dbo.History (
    Id           BIGINT IDENTITY(1,1) PRIMARY KEY,
    CreatedAt    DATETIME2 NOT NULL DEFAULT SYSUTCDATETIME(),
    Algorithm    NVARCHAR(50)  NOT NULL,
    Operation    NVARCHAR(20)  NOT NULL
        CHECK (Operation IN ('ENCRYPT','DECRYPT','SIGN','VERIFY')),
    InputLength  INT NOT NULL,
    Success      BIT NOT NULL
);
```

### 3. Mở project

1. Giải nén / mở thư mục `LAB3_MaHoaKhoaCongKhai`.
2. NetBeans: **File → Open Project** → chọn thư mục có `pom.xml`.
3. Đợi Maven resolve `mssql-jdbc`.

### 4. Build & chạy

**Console RSA (Bài 3.1):**

- Chuột phải `RSADemo.java` → **Run File**.
- Nhập kích thước khóa `2048` hoặc `3072`, rồi nhập bản rõ `HELLO RSA`.

**Các form Swing:**

| Form | Cách chạy |
|---|---|
| `frm_RSA` | Run File → Generate Keys → Encrypt/Decrypt |
| `frm_ECC` | Run File → Generate Keys → Encrypt/Decrypt; Save/Load Keys |
| `frm_RSA_AES` | Run File → Generate Keys → mã hóa văn bản dài |
| `frm_ECDSA` | Run File → Generate Keys → Sign / Verify |
| `frm_KetNoiSQL` | Nhập server/port/db/user/password → Test Connection |
| `frm_LichSu` | Refresh để xem `dbo.History` |
| `frm_Menu` | Menu chính mở các form trên |

**Maven (tùy chọn):**

```bash
cd LAB3_MaHoaKhoaCongKhai
mvn -q compile
mvn -q exec:java -Dexec.mainClass="week_03.RSADemo"
```

### 5. Bảo mật khóa

- Chỉ dùng **khóa thử nghiệm** cho lab.
- Không nộp / không chụp ảnh lộ **khóa riêng thật** hay mật khẩu SQL.
- File khóa minh họa dạng `PUBLIC=...` / `PRIVATE=...` (Base64).

## Các tình huống đã thực hiện & kết quả

### Bài 3.1 — RSA Console

| Tình huống | Dữ liệu / kỳ vọng | Kết quả |
|---|---|---|
| RSA-2048 mã hóa `HELLO RSA` | Giải mã đúng; giới hạn OAEP-SHA256 = **190 byte** | **PASS** |
| RSA-3072 mã hóa `HELLO RSA` | Giải mã đúng; giới hạn = **318 byte** | **PASS** |
| So sánh thời gian / độ dài bản mã | Ghi bảng so sánh 2048 vs 3072 | **PASS** |

**Bảng so sánh chạy thử (máy thực hành):**

| Cỡ khóa | Thời gian tạo khóa (ms) | Giới hạn bản rõ (byte) | Độ dài Base64 bản mã (`HELLO RSA`) | Giải mã đúng |
|---|---|---|---|---|
| 2048 | ~370 | 190 | ~344 | Có |
| 3072 | ~200–1500 (dao động) | 318 | ~512 | Có |

### Bài 3.2 — RSA Swing (`frm_RSA`)

| Tình huống | Kỳ vọng | Kết quả |
|---|---|---|
| Generate Keys 2048/3072 → Encrypt/Decrypt | Khôi phục đúng bản rõ | **PASS** |
| Mã hóa cùng bản rõ **hai lần** | Hai bản mã **khác nhau** (ngẫu nhiên OAEP) | **PASS** |

### Bài 3.3 — ECC / ECIES (`frm_ECC`, secp256r1)

| Tình huống | Kỳ vọng | Kết quả |
|---|---|---|
| Encrypt/Decrypt `HELLO ECC` | Giải mã đúng | **PASS** |
| Save Keys / Load Keys | Khôi phục cặp khóa thử nghiệm | **PASS** |
| Giải mã bằng khóa riêng khác | Thất bại | **PASS** |

### Bài 3.4 — Hệ mã lai RSA + AES (`frm_RSA_AES`)

| Tình huống | Kỳ vọng | Kết quả |
|---|---|---|
| Văn bản dài **> 1000 ký tự** | Encrypt + Decrypt đúng toàn bộ | **PASS** |
| Sửa 1 byte / ký tự bản mã | Giải mã thất bại (AES-GCM tag) | **PASS** |

### Bài 3.5 — ECDSA

| Tình huống | Kỳ vọng | Kết quả |
|---|---|---|
| Ký + xác minh `THONG DIEP A` | **VALID** | **PASS** |
| Đổi thành `THONG DIEP B` | **INVALID** | **PASS** |
| Đổi khóa xác minh | **INVALID** | **PASS** |

### Tích hợp SQL Server

| Tình huống | Kỳ vọng | Kết quả |
|---|---|---|
| `frm_KetNoiSQL` Test Connection | Kết nối DB `LAB3_MaHoaKhoaCongKhai` | **PASS** |
| Encrypt/Decrypt/Sign/Verify | Ghi `dbo.History` (Algorithm, Operation, InputLength, Success) | **PASS** |
| `frm_LichSu` + truy vấn SSMS | Xem được lịch sử / thống kê | **PASS** |

## Lỗi gặp phải và cách khắc phục

| Lỗi | Nguyên nhân | Cách khắc phục |
|---|---|---|
| RSA báo vượt giới hạn bản rõ | OAEP-SHA256 chỉ mã hóa ngắn (190/318 byte) | Dùng văn bản ngắn cho RSA thuần; văn bản dài dùng **RSA + AES** |
| Hai lần Encrypt RSA ra bản mã khác nhau | Đệm OAEP có ngẫu nhiên | Đúng hành vi; Decrypt vẫn ra cùng plaintext |
| ECC / RSA-AES giải mã thất bại | Sai khóa riêng hoặc bản mã bị sửa | Load đúng khóa; không chỉnh Base64 ciphertext |
| `No suitable driver` / SQL lỗi | Thiếu JDBC hoặc sai chuỗi kết nối | `mvn compile` để tải `mssql-jdbc`; bật `trustServerCertificate=true` nếu dùng cert tự ký |
| Chưa lưu được lịch sử | Chưa Test Connection thành công | Mở `frm_KetNoiSQL` → nhập đúng thông tin → Test Connection trước |
| Lộ khóa riêng khi nộp bài | Chụp ảnh / commit file PRIVATE thật | Chỉ dùng khóa thử nghiệm; che dòng PRIVATE trên ảnh minh họa |

## Cấu trúc thư mục (rút gọn)

```
LAB3_MaHoaKhoaCongKhai/
├── pom.xml
├── README.md
└── src/main/java/week_03/
    ├── RSADemo.java              # Bài 3.1 console
    ├── RSACipher.java / frm_RSA.java
    ├── ECCCipher.java / frm_ECC.java
    ├── RSA_AES_Cipher.java / frm_RSA_AES.java
    ├── CryptoSupport.java / FileTextIO.java
    ├── DbConfig.java / HistoryDao.java
    ├── frm_KetNoiSQL.java / frm_LichSu.java
    └── (Menu / ECDSA theo đề bài)
```

## Kết luận

Đã hoàn thành các nội dung Lab 3 theo mục tiêu: RSA console & Swing, ECC/ECIES, hệ mã lai RSA+AES, ECDSA, kết nối SQL Server và ghi lịch sử thao tác. Chỉ dùng khóa thử nghiệm; không nộp khóa riêng / mật khẩu thật.
