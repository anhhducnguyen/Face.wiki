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
+ xử lý ảnh bằng Python 
+ Từ raspberry pi 4 trả output restful api thời gian thực không xử lý dữ liệu, 
+ Python Restful Api thực hiện lưu, xử lý.. at backend (api)
+ web protal thực hiện tương tác dữ liệu (& Database).
