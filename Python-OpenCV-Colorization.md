##### [참고 사이트 : https://opentutorials.org/module/3811/22946](https://opentutorials.org/module/3811/22946)
##### 참고 서적 : 알짜배기 예제로 배우는 OpenCV (이정주 지음)

### Colorization 컬러 -> 흑백
1. OpenCV에서 제공하는 cvtColor 함수를 사용 합니다.
```
import cv2

img = cv2.imread("test.jpg")
img_gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)

cv2.imshow("img", img)
cv2.imshow("img_gray", img_gray)
cv2.waitKey()
```
<img width="500" height="500" src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=http%3A%2F%2Fcfile8.uf.tistory.com%2Fimage%2F2367AB4B57A74039010B47">

### Colorization 흑백 -> 컬러
1. Colorization 논문에서 제공하는 코드와 모델을 사용
2. opencv에서 제공하는 함수를 사용하여 만듬

[참고사이트](https://opentutorials.org/module/3811/22946)
```
import numpy as np
import cv2 as cv

if __name__ == '__main__':
    W_in = 224
    H_in = 224

    prototxt = "./colorization/colorization_deploy_v2.prototxt.txt"
    caffemodel = "./colorization/colorization_release_v2.caffemodel"
    kernel = "./colorization/pts_in_hull.npy"
    input = "./colorization/test1.jpg"

    # Select desired model
    net = cv.dnn.readNetFromCaffe(prototxt, caffemodel)

    pts_in_hull = np.load(kernel) # load cluster centers

    # populate cluster centers as 1x1 convolution kernel
    pts_in_hull = pts_in_hull.transpose().reshape(2, 313, 1, 1)
    net.getLayer(net.getLayerId('class8_ab')).blobs = [pts_in_hull.astype(np.float32)]
    net.getLayer(net.getLayerId('conv8_313_rh')).blobs = [np.full([1, 313], 2.606, np.float32)]

    if input:
        cap = cv.VideoCapture(input)
    else:
        cap = cv.VideoCapture(0)

    width = int(cap.get(cv.CAP_PROP_FRAME_WIDTH))
    height = int(cap.get(cv.CAP_PROP_FRAME_HEIGHT))

    imshowSize = (width, height)

    while cv.waitKey(1) < 0:
        hasFrame, frame = cap.read()
        if not hasFrame:
            cv.waitKey()
            break

        img_rgb = (frame[:,:,[2, 1, 0]] * 1.0 / 255).astype(np.float32)

        img_lab = cv.cvtColor(img_rgb, cv.COLOR_RGB2Lab)
        img_l = img_lab[:,:,0] # pull out L channel
        (H_orig,W_orig) = img_rgb.shape[:2] # original image size

        # resize image to network input size
        img_rs = cv.resize(img_rgb, (W_in, H_in)) # resize image to network input size
        img_lab_rs = cv.cvtColor(img_rs, cv.COLOR_RGB2Lab)
        img_l_rs = img_lab_rs[:,:,0]
        img_l_rs -= 50 # subtract 50 for mean-centering

        net.setInput(cv.dnn.blobFromImage(img_l_rs))
        ab_dec = net.forward()[0,:,:,:].transpose((1,2,0)) # this is our result

        (H_out,W_out) = ab_dec.shape[:2]
        ab_dec_us = cv.resize(ab_dec, (W_orig, H_orig))
        img_lab_out = np.concatenate((img_l[:,:,np.newaxis],ab_dec_us),axis=2) # concatenate with original image L
        img_bgr_out = np.clip(cv.cvtColor(img_lab_out, cv.COLOR_Lab2BGR), 0, 1)

        frame = cv.resize(frame, imshowSize)
        cv.imshow('origin', frame)
        cv.imshow('gray', cv.cvtColor(frame, cv.COLOR_RGB2GRAY))
        cv.imshow('colorized', cv.resize(img_bgr_out, imshowSize))

```
<img width="500" src="https://github.com/Agratos/opencv-study-group1/blob/main/Images/colorization%ED%9D%91%EB%B0%B1%EC%BB%AC%EB%9F%AC.PNG">