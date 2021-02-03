### 1. dlib와 CMAKE 설치
방법 참조 : https://sulastri.tistory.com/3

### 2. 얼굴 랜드마크
```
import cv2
import numpy as np
import dlib
 
img = cv2.imread('1.jpg')
img = cv2.resize(img,(0,0),None,0.6,0.6)
imgOriginal = img.copy()

detector = dlib.get_frontal_face_detector() 
imgGray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)
faces = detector(imgGray)
 

for face in faces:
    x1,y1 = face.left(),face.top()
    x2,y2 = face.right(),face.bottom()
    imgOriginal=cv2.rectangle(img, (x1, y1), (x2, y2), (0, 255, 0), 1)


cv2.imshow("Originial", imgOriginal)
cv2.waitKey(0)
```
<img width="250" height="250" src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2Fx5pqn%2FbtqVCcSIaO5%2FDWnKkxebAEOGARgH4Yeevk%2Fimg.png">