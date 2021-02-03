### ✔ 1주차 : 라이브러리 설치, 여러가지 인물 사진을 이용해서 얼굴 인식, 랜드마크 하기.

### 1. dlib 설치
방법 참조 : https://sulastri.tistory.com/3

### 2. 얼굴 랜드마크 하기
```
import cv2
import numpy as np
import dlib
 
img = cv2.imread('1.jpg') #이미지 불러오기
img = cv2.resize(img,(0,0),None,0.6,0.6)
imgOriginal = img.copy()
```
랜드마크를 하기 위해서는 dlib 라이브러리에서 predictor 클래스를 사용한다. predictor는 얼굴의 부위를 정의하는 일련의 점 위치를 출력한다. 이 경우 shape_predictor_68_face_landmarks.dat 파일을 사용하여 68개의 얼굴 랜드 마크를 찾는다. 이 파일을 기본 디렉토리에 추가해야함.
```
detector = dlib.get_frontal_face_detector() #dlib 라이브러리에서 get_frontal_face_detector () 함수를 사용해서 얼굴 감지함
predictor = dlib.shape_predictor("shape_predictor_68_face_landmarks.dat") 

imgGray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY) # 먼저 모델 사진을 그레이스케일로 바꾸고
faces = detector(imgGray) # 얼굴을 감지한다. 

for face in faces:
    x1,y1 = face.left(),face.top()
    x2,y2 = face.right(),face.bottom() #직사각형에 대한 꼭지점
    imgOriginal=cv2.rectangle(img, (x1, y1), (x2, y2), (0, 255, 0), 1)
    landmarks = predictor(imgGray,face) # 감지된 얼굴에서 landmarks를 찾기위해 for loop에서 사용한다.

    for n in range(68):
        x = landmarks.part(n).x
        y = landmarks.part(n).y
        cv2.circle(imgOriginal,(x,y),5,(50,50,255),cv2.FILLED)


cv2.imshow("Originial", imgOriginal)
cv2.waitKey(0)
```
여기서 putText 함수를 추가해서 각 점에 번호를 부여하고, 점들이 얼굴의 어떤 부위를 나타내는지 알 수 있다.
```	
cv2.putText(imgOriginal,str(n),(x,y-10),cv2.FONT_HERSHEY_COMPLEX_SMALL,0.8,(0,0,255),1)
```
### 얼굴 인식
<img width="270" height="310" src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2Fx5pqn%2FbtqVCcSIaO5%2FDWnKkxebAEOGARgH4Yeevk%2Fimg.png">
<img width="400" height="230" src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FbsyJo1%2FbtqVzRnWNgv%2FmyTr5MYy5ttkKDyJGcrw01%2Fimg.png">

### 얼굴 랜드마크, 넘버링
<img width="300" height="330" src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FboIeSR%2FbtqVAHST6QF%2Fiff1uPijbQ1ll6XQ96woE1%2Fimg.png"> <img width="300" height="330" src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FCBX3k%2FbtqVCbsIahX%2F35dskV3tku12bGjRE1ldM0%2Fimg.png">

### 참고 사이트
https://www.murtazahassan.com/courses/opencv-projects/lesson/lesson-6/
