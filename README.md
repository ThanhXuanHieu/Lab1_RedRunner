## Lab 01 - Khám phá dự án RedRunner

### Thông tin sinh viên
- **Họ tên**: Trần Xuan Hiếu
- **MSSV**: 2312617
- **Lớp**: CTK47A

### Mô tả
Bài thực hành Lab 01 môn **Game 2D Development with Unity**.  
Khám phá và phân tích dự án game **RedRunner** – một game Platformer 2D mã nguồn mở được phát triển bởi **Bayat Games** (MIT License), sử dụng **Unity 6** và **C#**.

### Các thay đổi đã thực hiện
1. **Thay đổi tốc độ chạy**  
   - Giá trị gốc: `8`  
   - Giá trị mới: `15`  
   - Kết quả: `[nhân vật chạy nhanh hơn, khó điều khiển hơn,...]`

2. **Thay đổi lực nhảy**  
   - Giá trị gốc: `12`  
   - Giá trị mới: `25`  
   - Kết quả: `[nhảy cao hơn, dễ/khó điều khiển, dễ vượt chướng ngại vật,...]`

3. **Thay đổi trọng lực (Gravity Scale)**  
   - Giá trị gốc: `1.5`  
   - Giá trị 0.5: `[nhân vật rơi chậm hơn, cảm giác “nhẹ” hơn,...]`  
   - Giá trị 3.0: `[nhân vật rơi nhanh, cảm giác “nặng” hơn, khó canh nhảy,...]`

4. **Thêm Coin vào Scene**  
   - Vị trí: `Phía trước nhân vật và vài vị trí khác`  
   - Kết quả: `[nhân vật có thể chạy đến và thu thập coin, UI coin tăng, có hiệu ứng âm thanh/particle nếu có,...]`



### Kiến thức đã học được
1. **Cấu trúc dự án Unity 2D**: hiểu cách tổ chức thư mục `Assets/` (Sprites, Sounds, Prefabs, Scripts, Scenes,...) và vai trò từng phần.  
2. **Thành phần cơ bản trong Unity**: nắm được khái niệm `Scene`, `GameObject`, `Component`, `Prefab`, `Script` và cách chúng kết hợp để tạo nên gameplay.  
3. **Hệ thống nhân vật và enemy**: hiểu cách điều khiển nhân vật (`Rigidbody2D`, `Collider2D`, `RedCharacter`), cách enemy tương tác và gây sát thương (`Enemy`, `Spike`, `Water`,...).  
4. **Sử dụng Git & GitHub**: biết cách `git status`, `git diff`, `git add`, `git commit` với message rõ ràng, `git push` lên repository cá nhân, cập nhật `README.md`.  
5. **Phân tích kiến trúc & design pattern**: nhận diện được `Singleton` (GameManager), `Object Pool`, `Observer` (event), và kế thừa (Enemy base class) trong dự án RedRunner.