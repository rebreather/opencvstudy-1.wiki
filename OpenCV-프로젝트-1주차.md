### ✔ 1주차 : 라이브러리 설치, 여러가지 인물 사진을 이용해서 얼굴 인식 하기.

### 1. dlib와 CMAKE 설치
방법 참조 : https://sulastri.tistory.com/3

### 2. 얼굴 랜드마크 하기
```
import cv2
import numpy as np
import dlib
 
img = cv2.imread('1.jpg')
img = cv2.resize(img,(0,0),None,0.6,0.6)
imgOriginal = img.copy()

detector = dlib.get_frontal_face_detector() #dlib 라이브러리에서 get_frontal_face_detector () 함수를 사용
imgGray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY) ##먼저 모델 사진을 그레이스케일로 바꾸고
faces = detector(imgGray) #얼굴을 감지한다.
 

for face in faces:
    x1,y1 = face.left(),face.top()
    x2,y2 = face.right(),face.bottom() #직사각형에 대한 꼭지점
    imgOriginal=cv2.rectangle(img, (x1, y1), (x2, y2), (0, 255, 0), 1)


cv2.imshow("Originial", imgOriginal)
cv2.waitKey(0)
```
<img width="270" height="310" src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2Fx5pqn%2FbtqVCcSIaO5%2FDWnKkxebAEOGARgH4Yeevk%2Fimg.png">
<img width="400" height="230" src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FbsyJo1%2FbtqVzRnWNgv%2FmyTr5MYy5ttkKDyJGcrw01%2Fimg.png">

### 인식 실패
<img width="250" height="350" src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FppQ06%2FbtqVFBYWo2O%2Fu6QgNldgQBfgiPXiFdSmP0%2Fimg.png">
