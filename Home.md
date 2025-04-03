Nhận diện khuôn mặt:

- Ứng dụng trong khảo thí
- Hệ thống nhận diện khuôn mặt trên raspberry pi 4 sử dụng thư viện face_recognition 
- Yolo v8: Chậm trên pi 4
- Trên hệ thống web: 
- Giao diện:
+ thời khóa biểu:
+ 

- Hai ảnh giống nhau khác nhau:
+ Nhập vào ảnh sinh viên so sánh 
+ Output: Mã sinh viên, ảnh giống nhau
+ Python api() đẩy data của sinh viên nhận diện được theo thời gian thực firebase, aws

Flow of Work:
+ xử lý ảnh bằng Python (Output: confidence level ảnh)
+ Add thông tin Student ID bằng voice Recogintion, hoặc text input
+ Chương trình được chạy trên Ras Pi 4.
+ [Backup] chương trình chạy trên EC2
+ Từ raspberry pi 4 trả output (studentID, image confidence Level) tới restful api thời gian thực không xử lý dữ liệu, 

Python Restful API:
+ input ( studentID, image Confidence Level)
+ Action: Save data (CSDL)
+ output: sucess or fail.

Python Restful API = web application.

+ Python Restful Api thực hiện lưu, xử lý.. at backend (api)

Cổng web:

+ web protal thực hiện tương tác dữ liệu (& Database).


Sơ đồ cấu trúc (structural Diagram)

 4. Chạy mô hình nhận diện trên server và gửi dữ liệu từ Raspberry Pi
Nếu Raspberry Pi 4 vẫn không đủ mạnh, bạn có thể:
✅ Dùng Raspberry Pi chỉ để thu hình ảnh, sau đó gửi ảnh lên server mạnh hơn để xử lý.
✅ Server chạy mô hình deep learning (FaceNet, ArcFace) để nhận diện rồi trả kết quả về Raspberry Pi.
✅ Cách này giúp hệ thống chạy nhanh hơn, nhưng cần có mạng LAN hoặc Internet.


