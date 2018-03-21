## 1. Mô hình camera, và các thông số của quá trình calib camera  
  ### 1.1. Mô hình camera  
  Mô hình pinhole camera là mô hình đơn giản nhất. Về mặt hình học, mô hình này
bao gồm một mặt phẳng ảnh I (Image plane) và một tâm điểm (Eyepoint) nằm trên mặt
phẳng tiêu cự (Focal plane-Pinhole plane), mô hình như sau:
![https://github.com/nguyentienlinh2611/3d-it/raw/master/1.png](https://github.com/nguyentienlinh2611/3d-it/raw/master/1.png)
Tuy nhiên, với mô hình như trên, ảnh của vật bị đảo ngược, do đó, ta
chuyển sang một mô hình tương đương nhưng sẽ giúp dễ dàng hơn trong quá trình tính
toán. Trong hình sau, đổi vị trí hai mặt phẳng Image plane và Pinhole plane
![https://github.com/nguyentienlinh2611/3d-it/raw/master/2.png](https://github.com/nguyentienlinh2611/3d-it/raw/master/2.png)
Một đặc điểm rất cơ bản của mô hình trên là tất cả những điểm ảnh
trên mặt phẳng ảnh được tạo thành bởi điểm vật qua sẽ thẳng hàng với và ,
có nghĩa là ba điểm , nằm trên một đường thẳng. Điểm còn được gọi là tâm
chiếu (Center of projection), đường thẳng qua vuông góc với và mặt phẳng tiêu cự
được gọi là trục quang (Optical axis), trục quang cắt mặt phẳng ảnh tại – được gọi
là Principal point.  
  ### 1.2. Thông số camera
  #### a. Thông số nội
  Gọi O (X, Y, Z) là hệ tọa độ camera, C (x, y) là hệ tọa độ của các điểm ảnh trên
mặt phẳng ảnh. Ta có thể nhận thấy:  ![https://github.com/nguyentienlinh2611/3d-it/raw/master/15.PNG](https://github.com/nguyentienlinh2611/3d-it/raw/master/15.PNG)  
  Trong thực tế, do principal point không bao giờ trùng với tâm ảnh mà có vị trí
so với tọa độ gốc quy ước là [cx, cy]. Do đó, một điểm ![https://github.com/nguyentienlinh2611/3d-it/raw/master/16.PNG](https://github.com/nguyentienlinh2611/3d-it/raw/master/16.PNG) ở tọa độ thực có tọa độ pixel khi được chiếu lên mặt phẳng ảnh là ![https://github.com/nguyentienlinh2611/3d-it/raw/master/17.PNG](https://github.com/nguyentienlinh2611/3d-it/raw/master/17.PNG)
<p align="center">  
  <img src="https://github.com/nguyentienlinh2611/3d-it/raw/master/18.PNG">
</p>  
  Ở đây, ta có hai giá trị khác nhau của tiêu cự theo hai phương. Nguyên nhân là
với một camera thông thường, imager luôn là hình chữ nhật chứ không phải hình
vuông tuyệt đối. Với là số pixel trên một đơn vị dài milimet; là chiều dài tiêu
cự thực tế theo milimet, thì <b> fx = F.sx, fy = F.sy. </b>  

  Các thông số <i> fx, fy, cx, cy </i> còn được gọi là các thông số nội. Chúng thường được
biểu diễn trong ma trận thông số nội M  

  Khi đó, ta có mối liên quan giữa tọa độ điểm ảnh với tọa độ điểm thực như sau: <b>q = MQ</b>  

  Với: <img src="https://github.com/nguyentienlinh2611/3d-it/raw/master/19.PNG">  
  #### b. Thông số ngoại:
  Một vật thể trong không gian thường được biểu diễn bởi một hệ tọa độ bất kỳ -
không phải hệ tọa độ camera. Do đó, để tính toán được trên các hệ tọa độ này, cách
đơn giản nhất là ta chuyển nó về hệ tọa độ camera. Giả sử rằng một điểm bất kỳ có tọa
độ <i>Pw</i> trong hệ tọa độ <b>W</b>(Object/World Coordinates) và có tọa độ <i>Po</i> trong hệ tọa độ
camera. Khi đó, <i>Pw</i> có thể chuyển về <i>Po</i> bằng một phép quay và một phép tịnh tiến.  
<p align="center">  
  <img src="https://github.com/nguyentienlinh2611/3d-it/raw/master/3.png">
  Với <img src="https://github.com/nguyentienlinh2611/3d-it/raw/master/20.PNG">
</p>  
  Ma trận <b>R</b> và vector <b>T</b> mô tả hướng, vị trí tương đối giữa hệ tọa độ thực world và
hệ tọa độ camera. Ma trận <b>R</b> chứa 3 phép quay và vector <b>T</b> chứa 1 phép tịnh tiến theo
vector <b>T</b>. Những thông số chứa trong <b>R</b> và <b>T</b> được gọi là những thông số ngoại của
camera.  
  #### 1.3. Lens Distortions
  Trong thực tế, không có thấu kính nào là tuyệt đối hoàn hảo. Điều này là do hạn
chế không thể tránh khỏi trong quá trình sản xuất các thấu kính. Và ngoài ra, cũng rất
khó để lắp đặt các thấu kính thẳng hàng một cách chính xác tuyệt đối. Do đó, ở đây,
chúng ta mô tả hai distortions chính đó là Radial distortion (gây ra do hình dáng của
lens kính) và Tangential Distortion (do quá trình lắp đặt hệ thống bên trong camera)
Chúng ta bắt đầu với Radial distortion. Các thấu kính của camera thực tế thường
gây ra các biến dạng ở rìa của imager. Điều này thường dẫn đến hệ quả gây ra hiện
tượng “barrel” hoặc “fish-eye”. Hình 3.4 cho ta gợi ý tại sao Radial Distortion xảy ra.
Những tia sáng càng xa trung tâm thấu kính càng bị bẻ cong hơn so với những tia đi
qua gần tâm.
  Đối với radial distortion, distortion bằng 0 ở tâm của ảnh (optical) và tăng dần
khi ra dần phía ngoài. Trong thực tế, distortion này nhỏ và có thể được mô tả nhờ khai triển Taylor quanh r = 0. Thông thường, chúng ta sử dụng 2 hệ số đầu tiên k1, k2.  
Với một số loại camera có biến dạng lớn, ta có thể sử dụng đến hệ sô thứ 3 k3.  
<p align="center">  
  <img src="https://github.com/nguyentienlinh2611/3d-it/raw/master/21.PNG">
</p>
  Trong đó, (x, y) là điểm trên ảnh, và (xcorrected, ycorected) là tọa độ mới sau khi
đã bù trừ distortion  
<p align="center">  
  <img src="https://github.com/nguyentienlinh2611/3d-it/raw/master/4.png">
</p>  
  Distortion phổ biến thứ hai đó là Tagential Distortion, được gây ra do lỗi quá
trình sản xuất làm cho lens không định vị song song hoàn toàn so với mặt phẳng ảnh  
Tangential Distortion được mô tả theo phương trình sau:
<p align="center">  
  <img src="https://github.com/nguyentienlinh2611/3d-it/raw/master/22.PNG">
</p>   
Vậy Có tổng cộng 5 hệ số ta cần để mô tả lens distortions. Năm hệ số này được
lưu trong 1 vector 5x1 khi tính toán <i>(k1, k2, p1, p2, k3 )</i> hoặc <i>(k1, k2, k3, k4, k5 )</i>
(theo đúng thứ tự này)  
<p align="center">  
  <img src="https://github.com/nguyentienlinh2611/3d-it/raw/master/5.png">
</p>   
  #### 1.4. Calibrate camera  
  Thực hiện quá trình calibbrate camera thực chất là tìm các thông số của camera
gồm 4 thông số nội <i>(fx, fy, cx, cy)</i>, 3 thông số ma trận xoay, 3 thông số của vector
tịnh tiến <i>(Tx, Ty, Tz)</i> và 5 hệ số distortion <i>(k1, k2, p1, p2, k3)</i> .
Quá trình calib thực chất là đi tìm các thông số này khi ta có các điểm <b>Q1, Q2, ... Qn </b> đã biết vị trí trong hệ tọa độ vật, và ảnh <b>q1, q2, ... qn </b> của chúng trên
mặt phẳng ảnh. Thông thường, để tạo các điểm này ta thường hay sử dụng chessboard.  
  Giả sử bỏ qua các hệ số distortion, có 10 thông số cần tìm. Như vậy cần xác định
ít nhất 5 điểm trên chessboard (mỗi điểm có tọa độ x, y, do đó có thể thiết lập được 2
phương trình từ 1 điểm)  
Giả sử có các điểm trong tọa độ thực là <img src="https://github.com/nguyentienlinh2611/3d-it/raw/master/28.PNG"> có ảnh
<b> qi = [xi, yi] (i=1,2,..n)</b>  
  Đặt <img src="https://github.com/nguyentienlinh2611/3d-it/raw/master/29.PNG">, <img src="https://github.com/nguyentienlinh2611/3d-it/raw/master/30.PNG">  
  Với <img src="https://github.com/nguyentienlinh2611/3d-it/raw/master/31.PNG">, <img src="https://github.com/nguyentienlinh2611/3d-it/raw/master/32.PNG">  
  Với <img src="https://github.com/nguyentienlinh2611/3d-it/raw/master/33.PNG"> là ma trận thông số nội của camera
  R, T là các ma trận xoay, tịnh tiến của camera  
  Theo quan hệ giữa các hệ tọa độ, có biểu thức sau:
<p align="center">  
  <img src="https://github.com/nguyentienlinh2611/3d-it/raw/master/34.PNG">
</p>   
  Đặt <b>H = M[R T]</b>
  <b>H</b> là ma trận 3x4, có thể được viết dưới dạng các vector theo hàng như sau
với <b>h1, h2, h3</b> là các vector 1x4  
<p align="center">  
  <img src="https://github.com/nguyentienlinh2611/3d-it/raw/master/35.PNG">  <br>
  Như vậy: <img src="https://github.com/nguyentienlinh2611/3d-it/raw/master/36.PNG">  <br>
  <img src="https://github.com/nguyentienlinh2611/3d-it/raw/master/37.PNG">  <br>
  <img src="https://github.com/nguyentienlinh2611/3d-it/raw/master/38.PNG">  <br>
  Suy ra: <img src="https://github.com/nguyentienlinh2611/3d-it/raw/master/39.PNG">  <br>
  <img src="https://github.com/nguyentienlinh2611/3d-it/raw/master/40.PNG">  <br>
  Do đó, hệ phương trình:  
  <img src="https://github.com/nguyentienlinh2611/3d-it/raw/master/41.PNG">  <br>
  Đặt <img src="https://github.com/nguyentienlinh2611/3d-it/raw/master/42.PNG">  <br>
</p>  
Hệ phương trình trở thành dạng Pm = 0 (hệ đồng nhất tuyến tính). Hệ này có
thể giải nhờ sử dụng phương pháp SVD (Singular Value Decomposition).  
Sau khi giải hệ phương trình này ta được ma trận <b>H = M [R T] </b>. Khi đó các thông
số của camera hoàn toàn có thể được xác định.  
