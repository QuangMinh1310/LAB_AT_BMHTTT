# LAB 2 — Mã hóa đối xứng hiện đại

## Thông tin sinh viên

| Mục | Nội dung |
|---|---|
| **Họ và tên** | Nguyễn Quang Minh |
| **MSSV** | 1150080105 |
| **Tên lab** | LAB 2 — Mã hóa đối xứng hiện đại |
| **Công nghệ** | Java Swing (Maven), NetBeans Form Designer, BouncyCastle |

## Phiên bản môi trường

| Thành phần | Phiên bản |
|---|---|
| Hệ điều hành | Windows 10/11 |
| JDK | JDK 17 trở lên (khuyến nghị JDK 17 LTS) |
| IDE | Apache NetBeans 17+ (hoặc IDE hỗ trợ Maven + Swing) |
| Build tool | Apache Maven 3.8+ |
| Thư viện | `mssql-jdbc` 12.8.1.jre11; `bcprov-jdk18on` 1.78.1 (Twofish) |
| Encoding | UTF-8 |

> Project cấu hình `maven.compiler.release=17` trong `pom.xml`.

## Cách dựng môi trường

### 1. Cài đặt phần mềm

1. Cài **JDK 17+** và thiết lập `JAVA_HOME`.
2. Cài **Apache Maven** (hoặc dùng Maven kèm NetBeans).
3. Cài **Apache NetBeans**.
4. *(Tùy chọn)* SQL Server — chỉ cần nếu làm phần kết nối CSDL / lịch sử. Phần nâng cao SQL **không bắt buộc** theo yêu cầu.

### 2. Mở project

1. Giải nén thư mục `LAB2_MaHoaHienDai`.
2. NetBeans: **File → Open Project** → chọn thư mục chứa `pom.xml`.
3. Đợi Maven tải dependency (`mssql-jdbc`, BouncyCastle).

### 3. Build & chạy

**Cách A — NetBeans (khuyến nghị):**

1. Vào `src/main/java/week_02/`.
2. Chuột phải form cần chạy (ví dụ `frm_DES.java`) → **Run File** (`Shift+F6`).
3. Nhập plaintext / key → bấm **Encrypt / Decrypt**.

**Cách B — Maven / dòng lệnh:**

```bash
cd LAB2_MaHoaHienDai
mvn -q compile
```

Chạy từng form, ví dụ:

```bash
mvn -q exec:java -Dexec.mainClass="week_02.frm_DES"
```

Các form chính: `frm_DES`, `frm_TripleDES`, `frm_AES`, `frm_RC4`, `frm_Twofish`.

### 4. Lưu ý khi chạy

- DES / TripleDES / AES / Twofish dùng **IV ngẫu nhiên** → ciphertext Base64 **đổi mỗi lần Encrypt**, nhưng Decrypt với đúng Key (và IV nếu form yêu cầu) vẫn ra đúng plaintext.
- Twofish cần thư viện **BouncyCastle** (đã khai báo trong `pom.xml`).
- Trạng thái “chưa kết nối SQL” là bình thường nếu không cấu hình SQL Server; Encrypt/Decrypt vẫn chạy độc lập.

## Các tình huống đã thực hiện & kết quả

| # | Thuật toán | Dữ liệu thử | Kết quả cần thấy | Kết quả |
|---|---|---|---|---|
| 2.1 | DES | Plaintext: `Xin chào Lab 2 - Mã hóa hiện đại!` / Key: `12345678` | Encrypt ra Base64; Decrypt trả lại đúng bản rõ | **PASS** |
| 2.2 | TripleDES | Cùng plaintext / Key đủ **24 ký tự** | Encrypt/Decrypt đúng; key sai độ dài báo lỗi | **PASS** |
| 2.3 | AES-GCM | Plaintext Lab 2 + Key `MatKhauAES@2026` | Encrypt/Decrypt đúng (AES-GCM) | **PASS** |
| 2.4 | RC4 | Plaintext = `Plaintext`, Key = `Key` | Ciphertext HEX = `BBF316E8D940AF0AD3` | **PASS** |
| 2.5 | Twofish | Generate IV → Encrypt với Key `Twofish@Lab2` | Decrypt đúng với cùng Key/IV | **PASS** |

### Kiểm thử bổ sung

| Tình huống | Mô tả | Kết quả |
|---|---|---|
| Encrypt → Decrypt | Giải mã lại ciphertext vừa tạo | **PASS** |
| TripleDES key ngắn | Nhập key không đủ 24 ký tự | **PASS** (form báo lỗi) |
| Twofish thiếu IV | Encrypt/Decrypt khi chưa Generate IV | **PASS** (form yêu cầu/sinh IV trước) |
| Open / Save file | Lưu / mở ciphertext qua file | **PASS** |

## Lỗi gặp phải và cách khắc phục

| Lỗi | Nguyên nhân | Cách khắc phục |
|---|---|---|
| `NoSuchAlgorithmException` / Twofish không chạy | Thiếu BouncyCastle trên classpath | Chạy `mvn compile` để tải `bcprov-jdk18on`; mở lại project trong NetBeans |
| TripleDES báo sai độ dài key | Key DES-EDE cần 24 byte (24 ký tự ASCII) | Nhập đúng 24 ký tự; không dùng key 8/16 ký tự |
| DES key lỗi | Key DES chuẩn 8 byte | Dùng key đúng 8 ký tự, ví dụ `12345678` |
| Ciphertext mỗi lần Encrypt khác nhau | IV ngẫu nhiên (DES/AES/Twofish…) | Đây là đúng hành vi; chỉ cần Decrypt khớp Key/IV |
| RC4 HEX không khớp `BBF316E8D940AF0AD3` | Sai plaintext/key hoặc format (Base64 thay vì HEX) | Nhập đúng `Plaintext` / `Key`; xem kết quả dạng HEX |
| Form báo chưa kết nối SQL | Chưa cấu hình SQL Server / không làm phần CSDL | Bỏ qua nếu không làm nâng cao; Encrypt/Decrypt vẫn dùng bình thường |
| Maven dependency đỏ trong NetBeans | Chưa resolve | Chuột phải project → **Reload Project** / **Build** |

## Cấu trúc thư mục (rút gọn)

```
LAB2_MaHoaHienDai/
├── pom.xml
├── README.md
└── src/main/java/week_02/
    ├── DESCipher.java / frm_DES.java
    ├── TripleDESCipher.java / frm_TripleDES.java
    ├── AESCipher.java / frm_AES.java
    ├── RC4Cipher.java / frm_RC4.java
    ├── TwofishCipher.java / frm_Twofish.java
    ├── CipherUtil.java / FileTextIO.java
    └── (SQL tùy chọn) DbConfig, UserDao, HistoryDao, frm_KetNoiSQL, frm_LichSu
```

## Kết luận

Đã hoàn thành các bài cơ bản Lab 2 (**DES, TripleDES, AES, RC4, Twofish**). Kết quả kiểm thử khớp hướng dẫn (đặc biệt RC4 khớp HEX chuẩn). Không làm phần nâng cao / không bắt buộc nộp cấu hình SQL.
