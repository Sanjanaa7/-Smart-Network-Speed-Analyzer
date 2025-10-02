# 📡 Trình phân tích tốc độ mạng thông minh (Smart Network Speed Analyzer)

[🇬🇧 English](README.md)

**Smart Network Speed Analyzer** là một ứng dụng desktop viết bằng Python giúp đo hiệu suất internet của bạn theo thời gian thực. Ứng dụng ghi nhận **ping**, **tốc độ tải xuống**, **tốc độ tải lên**, tính toán **Điểm sức khỏe Internet**, tự động lưu lại dữ liệu, và trực quan hóa xu hướng hiệu suất bằng các biểu đồ nền tối đẹp mắt.

---

## 🧾 Mô tả

Ứng dụng desktop Python kiểm tra tốc độ internet (ping, tải xuống, tải lên), tính toán Điểm sức khỏe Internet, ghi log kết quả, và hiển thị xu hướng hiệu suất bằng biểu đồ. Hữu ích cho việc giám sát theo thời gian thực và các mini-project về Mạng máy tính.

---

## 🚀 Tính năng

- ✅ Kiểm tra tốc độ internet chỉ với một cú nhấp chuột  
- 📶 Hiển thị ping, tải xuống, tải lên theo thời gian thực  
- 📈 Nhiều biểu đồ thể hiện xu hướng và thông tin chi tiết  
- 🌙 Giao diện tối (Dark mode) với Tkinter  
- 🧠 Điểm sức khỏe Internet thông minh (0–10)  
- 🕓 Tự động ghi log vào `logs.csv` kèm dấu thời gian  
- 📊 Biểu đồ cột hiển thị kết quả mới nhất  
- 📉 Biểu đồ đường cho hiệu suất và sức khỏe mạng theo thời gian  

---

## 🖥️ Công nghệ sử dụng

| Thành phần        | Công nghệ          |
|-------------------|--------------------|
| Ngôn ngữ           | Python 3.x         |
| Giao diện GUI      | Tkinter            |
| Module kiểm tra tốc độ | speedtest-cli   |
| Biểu đồ/Đồ thị     | matplotlib         |
| Ghi dữ liệu        | CSV                |

---

## ⚙️ Cách hoạt động

1. **Ping**: Đo độ trễ đến máy chủ kiểm tra (ms)  
2. **Tải xuống**: Tốc độ nhận dữ liệu từ máy chủ (Mbps)  
3. **Tải lên**: Tốc độ gửi dữ liệu lên máy chủ (Mbps)  
4. **Điểm sức khỏe**:  
   ```
   score = (download / 10) + (upload / 5) - (ping / 50)
   score = min(10, max(0, round(score, 2)))
   ```
   Điểm càng cao = mạng càng tốt  

5. **Biểu đồ**:  
   - Tải xuống/Tải lên/Ping theo thời gian  
   - Xu hướng Điểm sức khỏe Internet  
   - Biểu đồ cột cho kết quả kiểm tra mới nhất  

---

📚 Giấy phép  
Dự án này được cấp phép theo **MIT License**.  
Bạn có thể tự do sử dụng, chỉnh sửa, và phân phối phần mềm này, nhưng tác giả không chịu trách nhiệm về việc lạm dụng.  

__Được xây dựng bằng__

- Python  
- Jupyter Notebook  

__Thông tin về tôi__

Tên: Sanjanaa S  

Khóa học: Cử nhân Công nghệ – Trí tuệ Nhân tạo và Khoa học Dữ liệu  

Trường: Rajalakshmi Institute of Technology  

Năm học: Năm 3  

Email: sanjanaasrinivasan7@gmail.com  

LinkedIn: www.linkedin.com/in/sanjanaa-srinivasan-802ba5290  

GitHub: https://github.com/Sanjanaa7  
