# Ảnh sinh bằng AI

- **Model / công cụ:** Sử dụng FLUX.1-dev trên Google Colab, độ phân giải 1024 × 576, seed 82, 28 bước suy luận, hệ số hướng dẫn 3,5 và lượng tử hóa NF4. Sử dụng YOLO11m để hỗ trợ gán nhãn ban đầu, sau đó kiểm tra và chỉnh sửa bounding box.

- **Prompt (ghi các prompt đã dùng):**
  - **Mô tả chung:** Góc nhìn camera hành trình tại Việt Nam, camera cao 1,6 m, tỷ lệ ảnh 16:9, hình thể người và kích thước phương tiện tự nhiên.
  - **G1:** Trẻ em bước ra từ phía sau xe buýt đang đỗ tại khu dân cư hoặc khu vực trường học.
  - **G2:** Đường phố Hà Nội vào ban đêm, mưa lớn, người đi bộ băng qua đường, mặt đường ướt phản chiếu ánh sáng.
  - **G3:** Ngõ dân cư hẹp vào ban ngày, nhiều người đi bộ, ô tô đỗ hai bên đường.
  - **G4:** Đường giao thông có sương mù dày hoặc ngược sáng, phía trước có xe buýt, ô tô và người đi bộ.
  - **G5:** Giao thông đông đúc tại Việt Nam vào giờ cao điểm, nhiều ô tô, xe buýt, người đi bộ và người điều khiển xe máy.

- **Số ảnh sinh ra:** 60 ảnh. **Số ảnh giữ lại:** 30 ảnh, mỗi nhóm 6 ảnh. Tổng cộng 321 bounding box, gồm 120 person, 173 car và 28 bus. Trong đó có 137 box được đánh dấu che khuất và 25 box được đánh dấu cắt biên. Tệp XML đã vượt qua kiểm tra cấu trúc của bài lab.

- **Lỗi thường gặp ở ảnh AI:** Hình dạng bàn tay và tư thế người chưa tự nhiên, chữ trên phương tiện bị biến dạng, một số phương tiện chồng lấn khó phân biệt. Nhóm G1 chưa thể hiện rõ tình huống trẻ em bước ra từ phía sau xe buýt. Nhóm G5 còn một số đối tượng bị che khuất mạnh, khó xác định chính xác lớp và đường biên. Trong quá trình kiểm tra, đã thay thế 4 ảnh chưa phù hợp và giữ nguyên nhãn của 26 ảnh còn lại.

- **So với ảnh CARLA, ảnh AI hơn gì và kém gì:**
  - **Ưu điểm:** Bối cảnh giao thông Việt Nam đa dạng hơn, hình ảnh tương đối chân thực, linh hoạt thay đổi thời tiết, ánh sáng, mật độ phương tiện và tình huống giao thông thông qua prompt.
  - **Nhược điểm:** Khó kiểm soát chính xác hình học, vị trí và mức độ che khuất của đối tượng. Có thể xuất hiện lỗi hình thể người và phương tiện, không có sẵn thông tin độ sâu hoặc nhãn chính xác từ môi trường mô phỏng như CARLA. Vì vậy cần kiểm tra và chỉnh sửa nhãn trực quan trước khi sử dụng.