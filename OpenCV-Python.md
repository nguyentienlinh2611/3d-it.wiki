**Dịch lại từ [OpenCV API Reference](https://docs.opencv.org/3.0-beta/modules/refman.html)**
## 2.2. Camera Calibration và 3D Reconstruction
Camera Calibration (camera resectioning), là công việc ước tính các thông số(parameters) của thấu kính(lense), cảm biến ảnh(image sensor) của máy ảnh (camera). Bạn có thể sử dụng các thông số này để cân chỉnh lại hiện tượng biến dạng, đo kích thước một vật ngoài thế giới thực, tìm ra vị trí của camera khi chụp một bức hình. Những công việc đó cũng được sử dụng trong các ứng dụng như thị giác máy tính để phát hiện và đo đối tượng, trong robotics, hệ thống điều hướng, xây dựng ảnh 3D.
Một số ví dụ về thứ Camera Calibration có thể làm:  
![](https://www.mathworks.com/help/vision/ug/calibration_applications.png)  
Các thông số camera bao gồm các thông số nội, thông số ngoại, các hệ số biến dạng. Để ước tính các thông số camera, bạn cần có những điểm 3D thực và điểm ảnh 2D tương ứng. Bạn có thể có những điểm trên bằng cách sử dụng nhiều hình chụp của một mẫu để cân chỉnh ảnh, chẳng hạn là một bàn cờ. Sử dụng các ảnh đó, bạn có thể giải ra được thông số camera.  
Mô hình camera pinhole là một mô hình camera đơn giản. Bạn có thể bắt gặp mô hình camera này được cài đặt đơn giản khi người ta muốn xem hiện tượng nhật thực.  
Pinhole, Dịch ra nghĩa là lỗ kim. Mô hình gồm một hộp đen kín, được đục một lỗ nhỏ gọi là lỗ kim. Thuật ngữ gọi pinhole là Focal Point. Khoảng cách từ Focal Point tới màn nhận ảnh là Focal length. Độ mở (độ rộng) của pinhole gọi là Aperture ([Khẩu độ](https://snapshot.canon-asia.com/vietnam/article/vi/lesson-3-learning-about-aperture)).  
![](https://www.mathworks.com/help/vision/ug/camera_calibration_focal_point.png)  
Các thông số ảnh được biểu diễn bởi ma trận 3×4 được gọi là ma trận camera. Ma trận camera này ánh xạ cảnh thế giới thực 3D vào mặt phẳng ảnh. Thuật toán calibration tính ra ma trận camera sử dụng các thông số nội và thông số ngoại. Thông số ngoại của camera đại diện cho vị trí của camera trong thế giới 3D. Thông số nội của camera đại diện cho tâm quang và tiêu cự của camera.  
![](https://docs.opencv.org/3.0-beta/_images/math/363c6d531e851a1eb934e7d6f875d593e2dc6f37.png)  
hay  
![](https://docs.opencv.org/3.0-beta/_images/math/803e522ec37bc5bc609c0ef08373a350a819fc15.png)  
Trong đó:  
- (X,Y,Z) là tọa độ của điểm ảnh trong không gian ba chiều
- (u,v) là tọa độ của điểm ảnh hai chiều
- A là ma trận thông số nội của camera
- (cx,cy) là tâm ảnh, thường là điểm chính giữa ảnh
- fx,fy là độ dài tiêu cự biểu diễn ở đơn vị pixel  
Ma trận các thông số nội tại không phụ thuộc vào cảnh chụp. Vì vậy, một khi ước tính, nó có thể được sử dụng lại miễn là độ dài tiêu cự được cố định (trong trường hợp ống kính zoom). Ma trận joint rotation-translation được gọi là ma trận của các tham số bên ngoài. Nó được sử dụng để mô tả chuyển động của camera xung quanh một cảnh tĩnh, hoặc ngược lại, chuyển động không thay đổi hình dáng của một đối tượng ở phía trước của một máy ảnh tĩnh. Tức là, [R|t] dịch tọa độ của một điểm (X,Y,Z) đến một hệ tọa độ, cố định đối với máy ảnh. Với z≠0:  
![](https://docs.opencv.org/3.0-beta/_images/math/f51a5ba02487486308c29bef720f3186d18abac6.png)  
**Tham khảo:**  
[https://www.mathworks.com/help/vision/ug/camera-calibration.html](https://www.mathworks.com/help/vision/ug/camera-calibration.html)