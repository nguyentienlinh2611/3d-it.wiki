**Dịch lại từ [OpenCV API Reference](https://docs.opencv.org/3.0-beta/modules/refman.html)**
## 2.2. Camera Calibration và 3D Reconstruction
Camera Calibration (camera resectioning), là công việc ước tính các thông số(parameters) của thấu kính(lense), cảm biến ảnh(image sensor) của máy ảnh (camera). Bạn có thể sử dụng các thông số này để cân chỉnh lại hiện tượng biến dạng, đo kích thước một vật ngoài thế giới thực, tìm ra vị trí của camera khi chụp một bức hình. Những công việc đó cũng được sử dụng trong các ứng dụng như thị giác máy tính để phát hiện và đo đối tượng, trong robotics, hệ thống điều hướng, xây dựng ảnh 3D.<br>
Một số ví dụ về thứ Camera Calibration có thể làm:  
<p align="center">
<img src="https://www.mathworks.com/help/vision/ug/calibration_applications.png">  
</p>
Các thông số camera bao gồm các thông số nội, thông số ngoại, các hệ số biến dạng. Để ước tính các thông số camera, bạn cần có những điểm 3D thực và điểm ảnh 2D tương ứng. Bạn có thể có những điểm trên bằng cách sử dụng nhiều hình chụp của một mẫu để cân chỉnh ảnh, chẳng hạn là một bàn cờ. Sử dụng các ảnh đó, bạn có thể giải ra được thông số camera.  
Mô hình camera pinhole là một mô hình camera đơn giản. Bạn có thể bắt gặp mô hình camera này được cài đặt đơn giản khi người ta muốn xem hiện tượng nhật thực.  
Pinhole, Dịch ra nghĩa là lỗ kim. Mô hình gồm một hộp đen kín, được đục một lỗ nhỏ gọi là lỗ kim. Thuật ngữ gọi pinhole là Focal Point. Khoảng cách từ Focal Point tới màn nhận ảnh là Focal length. Độ mở (độ rộng) của pinhole gọi là Aperture (<a href="https://snapshot.canon-asia.com/vietnam/article/vi/lesson-3-learning-about-aperture">Khẩu độ</a>).  
<p align="center">
<img src="https://www.mathworks.com/help/vision/ug/camera_calibration_focal_point.png">  
</p>
<b>Tham khảo:</b>
<a href="https://www.mathworks.com/help/vision/ug/camera-calibration.html">https://www.mathworks.com/help/vision/ug/camera-calibration.html</a><br>
Các thông số ảnh được biểu diễn bởi ma trận 3×4 được gọi là ma trận camera. Ma trận camera này ánh xạ cảnh thế giới thực 3D vào mặt phẳng ảnh. Thuật toán calibration tính ra ma trận camera sử dụng các thông số nội và thông số ngoại. Thông số ngoại của camera đại diện cho vị trí của camera trong thế giới 3D. Thông số nội của camera đại diện cho tâm quang và tiêu cự của camera.
<p align="center">
<img src="https://docs.opencv.org/3.0-beta/_images/math/363c6d531e851a1eb934e7d6f875d593e2dc6f37.png"/>
</p>
hay
<p align="center">
<img src="https://docs.opencv.org/3.0-beta/_images/math/803e522ec37bc5bc609c0ef08373a350a819fc15.png"/>
</p>
Trong đó:  
<li> (X,Y,Z) là tọa độ của điểm ảnh trong không gian ba chiều
<li> (u,v) là tọa độ của điểm ảnh hai chiều
<li> A là ma trận thông số nội của camera
<li> (cx,cy) là tâm ảnh, thường là điểm chính giữa ảnh
<li> fx,fy là độ dài tiêu cự biểu diễn ở đơn vị pixel
Ma trận các thông số nội tại không phụ thuộc vào cảnh chụp. Vì vậy, một khi ước tính, nó có thể được sử dụng lại miễn là độ dài tiêu cự được cố định (trong trường hợp ống kính zoom). Ma trận joint rotation-translation được gọi là ma trận của các tham số bên ngoài. Nó được sử dụng để mô tả chuyển động của camera xung quanh một cảnh tĩnh, hoặc ngược lại, chuyển động không thay đổi hình dáng của một đối tượng ở phía trước của một máy ảnh tĩnh. Tức là, [R|t] dịch tọa độ của một điểm (X,Y,Z) đến một hệ tọa độ, cố định đối với máy ảnh. Với z≠0:
<p align="center">
<img src="https://docs.opencv.org/3.0-beta/_images/math/f51a5ba02487486308c29bef720f3186d18abac6.png"/>
</p>
Các ống kính thật thường có một số biến dạng, phần lớn là biến dạng xoay và biến dạng tiếp xúc. Vì vậy, mô hình trên được mở rộng như sau:<br>
<p align="center">
<img src="https://docs.opencv.org/3.0-beta/_images/math/86122d34cf1d64d800fb3a8613f83bba441e9a9d.png"/>
</p>
<b> k1, k2, k3, k4, k5, k6 </b> là các hệ số biến dạng xoay. <b>p1</b> và <b>p2</b> là hệ số biến dạng tiếp xúc. <b>s1, s2, s3, s4</b> là các hệ số biến dạng lăng kính mỏng. Các hệ số bậc cao không được xem xét trong OpenCV. Trong các chức năng dưới đây các hệ số được truyền hoặc trả về dưới dạng<br>
<p align="center">
<img src="https://docs.opencv.org/3.0-beta/_images/math/b3afc650f6193d47e0b087fe41b77844b8c75de5.png"/>
</p>
Các hệ số biến dạng không phụ thuộc vào cảnh. Do đó, chúng cũng thuộc về các thông số nội. Và chúng vẫn giữ nguyên bất kể độ phân giải hình ảnh. Ví dụ: nếu máy ảnh đã được hiệu chỉnh trên các hình ảnh có độ phân giải 320 x 240, hoàn toàn có thể sử dụng các hệ số biến dạng tương tự cho các hình ảnh 640 x 480 từ cùng một máy ảnh trong khi fx,fy cx và cy cần phải được tính lại.<br>
Các function dưới đây sử dụng mô hình trên để thực hiện những việc sau:<br>
<li>Dựng điểm 3D từ ảnh 2D với các thông số nội và ngoại.
<li>Tính các thông số ngoại với thông số nội, một vài điểm 3D và các phép chiếu của chúng được cho trước.
<li>Ước lượng các thông số nội và ngoại của máy ảnh từ nhiều khung cảnh của vật.
<li>Ước lượng vị trí tương đối và định hướng của stereo camera “heads” và tính toán sự chuyển đổi chỉnh lưu làm cho trục quang của máy ảnh song song.<br>
