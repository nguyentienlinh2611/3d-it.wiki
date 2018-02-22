## 1.1. Giới thiệu
Đây là trang wiki tổng hợp kiến thức để phục vụ cho dự án 3D It!, dự án được viết bằng Python, sử dụng thư viện OpenCV nhằm thực hiện việc dựng ảnh 3D từ ảnh 2D (3D Reconstruction). Hiện tại, trang wiki này sẽ cung cấp cho bạn kiến thức cơ bản về ngôn ngữ lập trình Python, thư viện OpenCV trong 3D Reconstruction. Mọi thành viên trong team có quyền bổ sung những kiến thức còn thiếu vào trang wiki này để cả nhóm cùng tham khảo. Hy vọng đây sẽ là nguồn tham khảo đầy đủ và tin cậy để dự án 3D It! được thành công.
## 1.2. Hướng dẫn cài đặt môi trường trên window
* Bước 1: Tải và cài đặt Python 3 tại [đây](https://www.python.org/downloads/) (nhớ check tùy chọn Add python to environment variables để có thể sử dụng Python ở chế độ cmd)
* Bước 2: Mở cmd rồi cài đặt numpy
`python -m pip install numpy`
và matplotlib
`python -m pip install matplotlib`
* Bước 3: Cài đặt OpenCV
`python -m pip install opencv-python`
* Bước 4: Test

Tải bức ảnh sau vào máy và chạy test script

![Clouds](https://www.solarianprogrammer.com/images/2016/09/17/clouds.jpg)

```
import cv2 
image = cv2.imread("clouds.jpg")
gray_image = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)
cv2.imshow("Over the Clouds", image)
cv2.imshow("Over the Clouds - gray", gray_image)
```
Nếu chạy code trên ra ảnh gốc (ở lệnh trước) và ảnh đen trắng (ở lệnh sau) thì bạn đã cài đặt thành công OpenCV Python trên máy.
## 1.3. Cài đặt MeshLab
Meshlab dùng để hiển thị file .PLY. Tải và cài đặt MeshLab về máy tại [đây](http://github.com/cnr-isti-vclab/meshlab/releases/download/v2016.12/MeshLab2016.12.exe)