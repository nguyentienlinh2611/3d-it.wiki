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
<li> (cx,cy) là điểm chính, thường là tâm ảnh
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

### calibrateCamera
Tìm các thông số nội và ngoại của máy ảnh từ nhiều khung cảnh của một vật hiệu chuẩn.
**Python**: `cv2.calibrateCamera(objectPoints, imagePoints, imageSize, cameraMatrix, distCoeffs[, rvecs[, tvecs[, flags[, criteria]]]]) → retval, cameraMatrix, distCoeffs, rvecs, tvecs`  
**Parameters**:	
- **objectPoints**  
Là vector của các điểm hiệu chuẩn mẫu trong không gian hiệu chuẩn mẫu. Vector ngoài có số phần tử bằng với số cảnh mẫu. Nếu cùng một vật hiệu chuẩn mẫu được chụp ở nhiều cảnh và nó là toàn cảnh, tất cả các vector sẽ giống nhau. Nếu mỗi vật mẫu khác nhau trong từng cảnh mẫu, các vector sẽ khác nhau.
- **imagePoints**  
Là vector của phép chiếu của điểm hiệu chuẩn mẫu. imagePoints.size() và objectPoints.size() và imagePoints[i].size() phải bằng objectPoints[i].size() với mỗi i.
- **imageSize**  
Kích thước của ảnh dùng để khởi tạo ma trận thông số nội.
- **cameraMatrix** (Output)  
Ma trận camera A. Nếu CV_CALIB_USE_INTRINSIC_GUESS và/hoặc CV_CALIB_FIX_ASPECT_RATIO được khai báo, một số hoặc tất cả fx, fy, cx, cy phải được khởi tạo trước khi gọi hàm.
- **distCoeffs** (Output)  
Vector hệ số biến dạng có thể có 4,5,8 hoặc 12 phần tử.
- **rvecs** (Output)  
Vector xoay được ước tính cho mỗi cảnh mẫu. Tức là, mỗi vector quay k-th cùng với vector dịch k-th tương ứng sẽ đưa mô hình hiệu chuẩn từ không gian 2D tới không gian 3D, tức là một vị trí thực của mẫu hiệu chuẩn trong khung nhìn k-th (k = 0 .. M -1).
- **tvecs** (Output)  
Vector dịch được ước tính cho mỗi cảnh mẫu.
- **flag**
Có thể đặt bằng 0 hoặc các giá trị dưới đây:  
  - **CV_CALIB_USE_INTRINSIC_GUESS**  
cameraMatrix chứa các giá trị ban đầu hợp lệ của fx, fy, cx, cy được tối ưu hóa hơn nữa. Nếu không, (cx, cy) ban đầu được đặt thành trung tâm hình ảnh (imageSize được sử dụng), và khoảng cách lấy nét được tính theo cách ít nhất là bình phương. Lưu ý, nếu biết các thông số nội, không cần phải sử dụng hàm này chỉ để ước lượng các tham số ngoại. Thay vào đó sử dụng resolvePnP().  
  - **CV_CALIB_FIX_PRINCIPAL_POINT**  
Điểm chính không thay đổi the global optimization. Nó nằm ở trung tâm hoặc ở một vị trí khác được khai báo khi CV_CALIB_USE_INTRINSIC_GUESS được đặt.  
  - **CV_CALIB_FIX_ASPECT_RATIO**  
Tỷ lệ fx / fy giữ nguyên như trong cameraMatrix. Khi CV_CALIB_USE_INTRINSIC_GUESS không được đặt, các giá trị đầu vào thực tế của fx và fy sẽ bị bỏ qua, chỉ có tỷ số của chúng được tính toán và sử dụng.  
  - **CV_CALIB_ZERO_TANGENT_DIST**  
Hệ số biến dạng tiếp xúc (p1,p2) được đặt bằng 0 và giữ nguyên.  
  - **CV_CALIB_FIX_K1,...,CV_CALIB_FIX_K6**  
Hệ số biến dạng xoay không thay đổi trong the optimization. Nếu CV_CALIB_USE_INTRINSIC_GUESS được đặt, hệ số từ ma trận distCoeffs được sử dụng, nếu không, nó được đặt bằng 0.  
  - **CV_CALIB_RATIONAL_MODEL**  
Các hệ số k4, k5, và k6 được bật. Để cung cấp khả năng tương thích ngược, flag bổ sung này phải được chỉ định rõ ràng để làm cho calibration function sử dụng mô hình hợp lý và trả lại 8 hệ số. Nếu flag không được đặt, calibration function trả về chỉ có 5 hệ số biến dạng.  
  - **CALIB_THIN_PRISM_MODEL**  
Các hệ số s1, s2, s3 và s4 được bật. Để cung cấp tính tương thích ngược, flag bổ sung này phải được chỉ định rõ ràng để làm cho calibration function sử dụng mô hình lăng kính mỏng và trả lại 12 hệ số. Nếu flag không được đặt, calibration function trả về chỉ có 5 hệ số biến dạng.  
- **criteria**  
Điều kiện dừng cho thuật toán tối ưu hóa lặp.  

Function này ước tính các tham số nội của camera và các tham số ngoại cho mỗi cảnh. Dựa vào thuật toán [Zhang2000] và [BouguetMCT]. Tọa độ 3D của đối tượng và hệ số phép chiếu của chúng trong mỗi cảnh phải được khai báo. Điều này có thể làm được bằng cách sử dụng một vật như là một hình khối được biết trước và các đặc điểm dễ phát hiện. Vật như thế được gọi là một calibration rig hoặc calibration pattern, và OpenCV hỗ trợ bàn cờ như là một calibration rig (xem findChessboardCorners() ). Hiện tại, khởi tạo các tham số nội (khi CV_CALIB_USE_INTRINSIC_GUESS không được đặt) chỉ được triển khai cho các calibration rig phẳng (trong đó Z-tọa độ của các điểm đối tượng phải là tất cả các số không). 3D calibration rig cũng có thể được sử dụng miễn là cameraMatrix ban đầu được cung cấp.  
 
Thuật toán thực hiện các bước sau:  
  1. Tính các thông số nội (tùy chọn chỉ có khả dụng cho các calibration rig phẳng) hoặc đọc chúng từ các tham số đầu vào. Đặt các hệ số biến dạng bằng 0, trừ khi một số CV_CALIB_FIX_K? được xác định.
  2. Ước tính vị trí ban đầu của máy ảnh nếu có các thông số nội. Điều này được thực hiện bằng cách sử dụng solutionPnP ().
  3. Chạy thuật toán global optimization Levenberg-Marquardt để giảm thiểu lỗi dựng hình, nghĩa là tổng số khoảng cách bình phương giữa điểm quan sát được điểm imagePoints và điểm dựng  các đối tượng(sử dụng các ước tính hiện tại đối với các thông số của máy ảnh và các đối tượng đặt ra). Xem projectPoints () để biết chi tiết.  
Nếu không, Hàm trả về lỗi final re-projection error.  
Lưu ý: Nếu sử dụng lưới không vuông (= non-NxN) và findChessboardCorners () để hiệu chuẩn, và calibrateCamera trả về các giá trị xấu (hệ số biến dạng zero, sai số tâm ảnh lớn (w / 2-0.5, h / 2-0.5) , và những khác biệt lớn giữa fx và fy(tỷ lệ 10: 1 hoặc nhiều hơn)), thì có thể bạn đã sử dụng patternSize = cvSize (rows, cols) thay vì sử dụng patternSize = cvSize (cols, rows) trong findChessboardCorners ().  

### calibrationMatrixValues
Tính các thông số hữu dụng của camera từ ma trận camera
**Python**:`cv2.calibrationMatrixValues(cameraMatrix, imageSize, apertureWidth, apertureHeight) → fovx, fovy, focalLength, principalPoint, aspectRatio`  
**Parameters**:	 
- **cameraMatrix** (Input)  
Ma trận đầu vào của cameraMatrix, có thể tính được nhờ calibrateCamera() hoặc stereoCalibrate().
- **imageSize** (Input)  
Kích thước ảnh tính bằng pixel.
- **apertureWidth** (Input)  
Chiều dài của cảm biến tính bằng mm.
- **apertureHeight** (Input)  
Chiều cao của cảm biến tính bằng mm.
- **fovx** (Output)  
Trường đầu ra của xem theo độ dọc theo trục cảm biến ngang.
- **fovy** (Output)  
Trường đầu ra của xem theo độ dọc theo trục cảm biến thẳng đứng.
- **focalLength** (Output)  
Tiêu cự của ống kính mm.
- **principalPoint**  (Output)  
Điểm chính tính bằng mm.
- **aspectRatio** (Output)  
fy/fx.

### composeRT
Kết hợp hai phép tịnh tiến và xoay.
**Python**: `cv2.composeRT(rvec1, tvec1, rvec2, tvec2[, rvec3[, tvec3[, dr3dr1[, dr3dt1[, dr3dr2[, dr3dt2[, dt3dr1[, dt3dt1[, dt3dr2[, dt3dt2]]]]]]]]]]) → rvec3, tvec3, dr3dr1, dr3dt1, dr3dr2, dr3dt2, dt3dr1, dt3dt1, dt3dr2, dt3dt2`  
**Parameters**:	 
- **rvec1** (Input)  – Vector xoay thứ nhất.
- **tvec1** (Input)  – Vector tịnh tiến thứ hai.
- **rvec2** (Input)  – Vector xoay thứ hai.
- **tvec2** (Input)  – Vector tịnh tiến thứ hai.
- **rvec3** (Output) – Vectơ quay của phép chồng chéo.
- **tvec3** (Output) - Vector tịnh tiến của phép chồng chéo.
- **dxdx** (Output,Optional)  – output derivatives of rvec3 or tvec3 with regard to rvec1, rvec2, tvec1 and tvec2, respectively.
(Xem)

### computeCorrespondEpilines
Đối với các điểm trong một hình ảnh của một cặp stereo, tính các epilines tương ứng trong hình ảnh khác.
**Python**: `cv2.computeCorrespondEpilines(points, whichImage, F[, lines]) → lines`  
**Parameters**:  
- **points** (Input)     - N \times 1 or  1 \times N ma trận kiểu CV_32FC2 hoặc vector<Point2f> .
- **whichImage** (Input) – Chỉ số của ảnh (1 hoặc 2 ) chứa các điểm.
- **F** (Input)          – Ma trận Fundamental có thể tính bằng findFundamentalMat() hoặc stereoRectify() .
- **lines** (Output)     - Mảng của các đường epipolar tương ứng với các điểm trong hình ảnh khác. Mỗi đường ax + by + c=0 được kí hiệu bằng 3 số  (a, b, c) .  

### correctMatches
Tinh chỉnh tọa độ của các điểm tương ứng.
**Python**: `cv2.correctMatches(F, points1, points2[, newPoints1[, newPoints2]]) → newPoints1, newPoints2`  
**Parameters**:  
- **F** (Input) – Ma trận fundamental 3x3.
- **points1** (Input) – 1xN mảng chứa tập các điểm đầu tiên.
- **points2** (Input) – 1xN mảng chứa tập các điểm thứ hai.
- **newPoints1** (Output) – The optimized points1.
- **newPoints2** (Output) – The optimized points2.
Function này thực hiện Phương pháp Optimal Triangulation (xem Multiple View Geometry). Đối với mỗi điểm tương ứng điểm điểm 1 [i] <-> điểm 2 [i], và một ma trận fundamental F, nó tính toán các tương ứng mới newPoints1 [i] <-> newPoints2 [i] giảm thiểu sai số hình học ![](https://docs.opencv.org/3.0-beta/_images/math/628211a603e8e7dfff3bbfc475051c9b7b84f935.png)(trong đó d(a,b) khoảng cách giữa các điểm a và b) phụ thuộc vào sự ràng buộc epipolar ![](https://docs.opencv.org/3.0-beta/_images/math/78e17b3774e976bf73a920c4fee22c44421c4086.png).  

### decomposeProjectionMatrix
Phân tích một ma trận chiếu thành một ma trận quay và một ma trận máy ảnh.  
**Python**: `cv2.decomposeProjectionMatrix(projMatrix[, cameraMatrix[, rotMatrix[, transVect[, rotMatrixX[, rotMatrixY[, rotMatrixZ[, eulerAngles]]]]]]]) → cameraMatrix, rotMatrix, transVect, rotMatrixX, rotMatrixY, rotMatrixZ, eulerAngles`  
**Parameters**:	 
- **projMatrix** (Input) – Ma trận chiếu đầu vào 3x4.
- **cameraMatrix** (Output) – Ma trận máy ảnh 3x3 K.
- **rotMatrix** (Output) – Ma trận quay 3x3 bên ngoài R.
- **transVect** (Output) –  Ma trận tịnh tiến 4x1 T.
- **rotMatrX** (Output,Optional) – ma trận 3x3 quay xung quanh trục x.
- **rotMatrY** (Output,Optional) – ma trận 3x3 quay xung quanh trục y.
- **rotMatrZ** (Output,Optional) – ma trận 3x3 quay xung quanh trục z.
- **eulerAngles** (Output,Optional) – vector ba phần tử chứa ba góc Euler xoay theo độ.  


### drawChessboardCorners
Vẽ các góc được phát hiện của bàn cờ.
**Python**: `cv2.drawChessboardCorners(image, patternSize, corners, patternWasFound) → image`
**Parameters**:  
- **image** (Input) – Hình ảnh đích. Nó phải là một hình ảnh màu 8-bit.
- **patternSize** (Input) – Số góc bên trong mỗi hàng và cột của bàn cờ (patternSize = cv :: Size (points_per_row, points_per_column)).
- **corners** (Input) – Mảng các góc được phát hiện, đầu ra của findChessboardCorners.
- **patternWasFound** (Input) – Cho biết đã hoàn thành bảng hay chưa. Giá trị trả lại của findChessboardCorners () phải được truyền vào đây.  
Function này vẽ các góc cờ riêng lẻ hoặc hình tròn màu đỏ nếu không tìm thấy bảng,hoặc colored corners nối với các đường nếu bảng đã được tìm thấy.  

### findChessboardCorners
Tìm vị trí các góc bên trong bàn cờ vua.
**Python**: `cv2.findChessboardCorners(image, patternSize[, corners[, flags]]) → retval, corners`
**Parameters**:	 
- **image** (Input) – Ảnh bàn cờ. Nó phải là một màu xám 8-bit hoặc hình ảnh màu.
- **patternSize** (Input) – Số góc bên trong mỗi hàng và cột bàn cờ (patternSize = cvSize (points_per_row, points_per_colum) = cvSize (cột, hàng)).
- **corners** (Output) – Mảng của các góc được phát hiện.
- **flags** (Input) – Có thể đặt bằng 0 hoặc các giá trị dưới đây:  
  - **CV_CALIB_CB_ADAPTIVE_THRESH** Sử dụng adaptive thresholding để chuyển hình ảnh sang màu đen trắng, chứ không phải là fixed threshold level(tính từ độ sáng trung bình của ảnh).
  - **CV_CALIB_CB_NORMALIZE_IMAGE** Chuẩn hoá hình ảnh gamma bằng equaliserHist () trước khi áp dụng fixed hoặc adaptive thresholding.
  - **CV_CALIB_CB_FILTER_QUADS** Chuẩn hoá hình ảnh gamma bằng equaliserHist () trước khi áp dụng fixed hoặc adaptive thresholding.
  - **CALIB_CB_FAST_CHECK** Kiểm tra nhanh trong ảnh, tìm kiếm các góc của bàn cờ và tắt lời gọi nếu không tìm thấy.  

Function xác định xem hình ảnh đầu vào - là các góc nhìn của bàn cờ và xác định vị trí các góc trong các ô cờ. Hàm trả về một giá trị khác không nếu tất cả các góc được tìm thấy và chúng được đặt theo thứ tự nhất định (từng hàng, từ trái sang phải trong mỗi hàng). Nếu function không tìm thấy tất cả các góc hoặc sắp xếp lại chúng, nó sẽ trả về 0. Ví dụ, một bàn cờ thường có 8 x 8 ô vuông và 7 x 7 góc bên trong, tức là các điểm mà các ô màu đen chạm nhau. Các tọa độ được phát hiện là gần đúng và để xác định vị trí của chúng chính xác hơn, hàm sẽ gọi cornerSubPix (). Bạn cũng có thể sử dụng hàm gócSubPix () với các tham số khác nhau nếu các tọa độ trả về không chính xác.  
**Lưu ý**: Function yêu cầu không gian trắng  xung quanh bảng(như một đường viền rộng vuông, càng rộng càng tốt) để làm cho việc phát hiện dễ dàng hơn trong các môi trường khác nhau.  


### findCirclesGrid
Tìm các trung tâm trong lưới tròn.
**Python**: `cv2.findCirclesGrid(image, patternSize[, centers[, flags[, blobDetector]]]) → retval, centers`  
**Parameters**:	 
- **image** (Input) – lưới xem các vòng tròn đầu vào; là một ảnh màu xám 8-bit hoặc ảnh màu.
- **patternSize** (Input) – số vòng trên mỗi hàng và cột ( patternSize = Size(points_per_row, points_per_colum) ).
- **centers** (Output) – mảng của các tâm được phát hiện.
- **flags** (Input) – Có thể đặt bằng 0 hoặc các giá trị dưới đây:  
  - **CALIB_CB_SYMMETRIC_GRID** sử dụng mô hình đối xứng của vòng tròn
  - **CALIB_CB_ASYMMETRIC_GRID** sử dụng mô hình vòng tròn không đối xứng.
  - **CALIB_CB_CLUSTERING** sử dụng một thuật toán đặc biệt để phát hiện lưới. Nó là mạnh mẽ hơn để miêu tả biến dạng nhưng nhạy cảm hơn với nền lộn xộn.
- **blobDetector** (Input) – tính năng phát hiện đốm như quầng đen trên nền ánh sáng.  
Function xác định hình ảnh đầu vào có chứa một mạng lưới các vòng tròn. Nếu có, function này sẽ định vị trung tâm vòng tròn. Hàm trả về một giá trị khác không nếu tất cả các trung tâm đã được tìm thấy và chúng đã được đặt theo một thứ tự nhất định (từng hàng, từ trái sang phải trong mỗi hàng). Nếu không, nếu chức năng không tìm thấy tất cả các góc hoặc sắp xếp lại chúng, nó sẽ trả về 0.  
**Lưu ý**: Function yêu cầu không gian trắng  xung quanh bảng(như một đường viền rộng vuông, càng rộng càng tốt) để làm cho việc phát hiện dễ dàng hơn trong các môi trường khác nhau.  