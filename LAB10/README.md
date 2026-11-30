# LAB 1 — Mã hóa đối xứng cổ điển

## Thông tin sinh viên

| Mục | Nội dung |
|---|---|
| **Họ và tên** | Nguyễn Quang Minh |
| **MSSV** | 1150080105 |
| **Tên lab** | LAB 1 — Mã hóa đối xứng cổ điển |
| **Công nghệ** | Java Swing (Maven), NetBeans Form Designer |

## Phiên bản môi trường

| Thành phần | Phiên bản |
|---|---|
| Hệ điều hành | Windows 10/11 |
| JDK | JDK 17 trở lên (khuyến nghị JDK 17 LTS; máy chạy thử dùng Java 25 cũng được) |
| IDE | Apache NetBeans 17+ (hoặc IDE hỗ trợ Maven + Swing) |
| Build tool | Apache Maven 3.8+ |
| Encoding | UTF-8 |

> Project cấu hình `maven.compiler.release=17` trong `pom.xml`.

## Cách dựng môi trường

### 1. Cài đặt phần mềm

1. Cài **JDK 17+** và thêm `JAVA_HOME` vào biến môi trường.
2. Cài **Apache Maven** (hoặc dùng Maven kèm theo NetBeans).
3. Cài **Apache NetBeans** (khuyến nghị vì project dùng file `.form`).

### 2. Mở project

1. Giải nén thư mục `LAB1_MaHoaCoDien`.
2. NetBeans: **File → Open Project** → chọn thư mục chứa `pom.xml`.
3. Đợi NetBeans resolve dependency Maven (nếu có).

### 3. Build & chạy

**Cách A — NetBeans (khuyến nghị):**

1. Vào `src/main/java/week_01/`.
2. Chuột phải form cần chạy (ví dụ `frm_Caesar.java`) → **Run File** (`Shift+F6`).
3. Form Swing hiện ra → nhập dữ liệu → bấm **Encrypt / Decrypt**.

**Cách B — Maven / dòng lệnh:**

```bash
cd LAB1_MaHoaCoDien
mvn -q compile
```

Sau đó chạy từng form (ví dụ Caesar):

```bash
mvn -q exec:java -Dexec.mainClass="week_01.frm_Caesar"
```

Các form tương ứng: `frm_Caesar`, `frm_Vigenere`, `frm_RailFence`, `frm_Playfair`, `frm_Transposition`, `frm_Autokey`.

### 4. Lưu ý

- Phần nâng cao (Tổng hợp + SQL Server, phân tích tấn công) **không làm** theo yêu cầu giảng viên.
- Mỗi form hỗ trợ **Encrypt**, **Decrypt**, **Open/Save file**.

## Các tình huống đã thực hiện & kết quả

| # | Thuật toán | Plaintext | Key | Ciphertext kỳ vọng | Kết quả |
|---|---|---|---|---|---|
| 1.1 | Caesar | `HELLO` | `3` | `KHOOR` | **PASS** |
| 1.2 | Vigenère | `HELLO` | `KEY` | `RIJVS` | **PASS** |
| 1.3 | Rail Fence | `HELLO WORLD` | `3` | `HOREL OLLWD` | **PASS** |
| 1.4 | Playfair | `HELLOWORLD` | `KEYWORD` | `GYIZSCOKCFBU` | **PASS** |
| 1.5 | Transposition | `BAOMAT` | `2,3,1` | `AAOTBM` | **PASS** |
| 1.6 | Autokey | `HELLO` | `KEY` | `RIJSS` | **PASS** |

### Kiểm thử bổ sung

| Tình huống | Mô tả | Kết quả |
|---|---|---|
| Encrypt → Decrypt | Giải mã lại ciphertext vừa tạo, nhận đúng plaintext gốc | **PASS** |
| Open / Save file | Lưu ciphertext ra file `.txt` rồi mở lại vào form | **PASS** |
| Key sai / rỗng | Nhập key không hợp lệ → form báo lỗi, không crash | **PASS** |

## Lỗi gặp phải và cách khắc phục

| Lỗi | Nguyên nhân | Cách khắc phục |
|---|---|---|
| NetBeans báo *Unsupported source version* / không build được | JDK trên máy thấp hơn 17 hoặc Project Properties sai | Cài JDK 17+, trong NetBeans chọn **Tools → Java Platforms**, set Project JDK = 17 |
| `mvn` không nhận trên PowerShell | Maven chưa thêm vào `PATH` | Cài Maven, thêm `...\apache-maven\bin` vào PATH, mở lại terminal |
| Playfair ra kết quả khác bảng kiểm thử | Quên bấm **Generate Key Matrix** trước khi Encrypt, hoặc plaintext còn khoảng trắng | Nhập key → Generate matrix → Encrypt; dùng `HELLOWORLD` (không dấu cách) |
| Rail Fence lệch khoảng trắng | Xử lý space trong plaintext | Giữ nguyên space theo đề; kiểm tra lại với `HELLO WORLD` + key `3` → `HOREL OLLWD` |
| Transposition sai kết quả | Key phải là thứ tự cột dạng `2,3,1` | Nhập đúng `2,3,1` (có dấu phẩy), không nhập số cột kiểu khác |
| Font tiếng Việt trên form bị lỗi | Console/IDE không UTF-8 | Project Encoding = UTF-8; NetBeans: **Project Properties → Sources → Encoding = UTF-8** |

## Cấu trúc thư mục (rút gọn)

```
LAB1_MaHoaCoDien/
├── pom.xml
├── README.md
└── src/main/java/week_01/
    ├── CaesarCipher.java / frm_Caesar.java
    ├── VigenereCipher.java / frm_Vigenere.java
    ├── RailFenceCipher.java / frm_RailFence.java
    ├── PlayfairCipher.java / frm_Playfair.java
    ├── TranspositionCipher.java / frm_Transposition.java
    ├── AutokeyCipher.java / frm_Autokey.java
    └── FileTextIO.java
```

## Kết luận

Đã hoàn thành đủ **6 bài cơ bản** Lab 1. Kết quả mã hóa khớp bảng kiểm thử trong tài liệu hướng dẫn. Không làm phần nâng cao (SQL / tấn công).
