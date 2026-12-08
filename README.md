# Escape from HUST

Game chạy-bắn và đánh boss kiểu Cuphead, lấy bối cảnh Đại học Bách khoa Hà Nội. Người chơi nhập vai sinh viên vượt qua ba môn thi — **Nhập môn Lập trình**, **Giải tích 1** và **Vật lý đại cương** — với hệ thống vũ khí toán học (Phép cộng, Phép nhân, Tích phân, Số Pi), chiêu đặc biệt, nội tại và các trận đánh boss nhiều giai đoạn.

## Cách chạy game

Yêu cầu **JDK 17 trở lên**. Chạy lệnh trong thư mục gốc của dự án (thư mục chứa `src` và `assets`).

**Windows (PowerShell):**

```powershell
javac -encoding UTF-8 -d out (Get-ChildItem src -Recurse -Filter *.java).FullName
java -cp out Main
```

**macOS / Linux:**

```bash
javac -encoding UTF-8 -d out $(find src -name "*.java")
java -cp out Main
```

### Mở bằng IDE

Mở đúng thư mục gốc của dự án (nếu giải nén file zip từ GitHub mà có thư mục lồng nhau thì mở thư mục bên trong):

- **VS Code:** cài *Extension Pack for Java*, mở thư mục và bấm **Run** trên cấu hình `"Escape from HUST"`.
- **IntelliJ IDEA:** chọn **Open** thư mục, chọn JDK 17+ khi được hỏi và chạy cấu hình `"Escape from HUST"`.
