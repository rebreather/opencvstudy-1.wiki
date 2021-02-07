### ✔ 1단계 라이브러리 설치, 다양한 얼굴 인식(노인, 어린이, 어두운사진에서 etc)
### 1. dlib 설치
방법 참조 : https://sulastri.tistory.com/3

### 2. 얼굴 인식
```
import cv2
import numpy as np
import dlib
 
img = cv2.imread('sweethome.jpg')
img = cv2.resize(img,(0,0),None,0.8,0.8)
imgOriginal = img.copy()

detector = dlib.get_frontal_face_detector() #dlib 라이브러리에서 get_frontal_face_detector () 함수를 사용

predictor = dlib.shape_predictor("shape_predictor_68_face_landmarks.dat") #랜드 마크를 찾기 위해서 필요함


imgGray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY) #먼저 모델 사진을 그레이스케일로 바꾸고
faces = detector(imgGray) #얼굴을 감지한다.

for face in faces:
    x1,y1 = face.left(),face.top()
    x2,y2 = face.right(),face.bottom() #직사각형에 대한 꼭지점
    imgOriginal=cv2.rectangle(img, (x1, y1), (x2, y2), (0, 255, 0), 1)
    landmarks = predictor(imgGray,face)

cv2.imshow("Originial", imgOriginal)
cv2.waitKey(0)
```
### 얼굴 인식
<img width="270" height="310" src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2Fx5pqn%2FbtqVCcSIaO5%2FDWnKkxebAEOGARgH4Yeevk%2Fimg.png">
<img width="400" height="230" src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FbsyJo1%2FbtqVzRnWNgv%2FmyTr5MYy5ttkKDyJGcrw01%2Fimg.png">
<img width="270" height="230" src="https://github.com/rebreather/opencvstudy-1/blob/main/%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8%20%EC%9D%B4%EB%AF%B8%EC%A7%80/%EC%96%B4%EB%B2%A4%EC%A0%B8%EC%8A%A4%20%EC%96%BC%EA%B5%B4%20%EA%B2%80%EC%B6%9C.PNG">


### 얼굴 인식 실패
<img width="250" height="250" src="https://github.com/rebreather/opencvstudy-1/blob/main/%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8%20%EC%9D%B4%EB%AF%B8%EC%A7%80/%ED%95%A0%EB%A8%B8%EB%8B%88%20%EC%96%BC%EA%B5%B4%20%EA%B2%80%EC%B6%9C%20%EC%8B%A4%ED%8C%A8.PNG">
<img width="250" height="330" src="https://github.com/rebreather/opencvstudy-1/blob/main/%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8%20%EC%9D%B4%EB%AF%B8%EC%A7%80/%EC%8A%A4%EC%9C%84%ED%8A%B8%ED%99%88%20%ED%8F%AC%EC%8A%A4%ED%84%B0%20%EC%96%BC%EA%B5%B4%20%EA%B2%80%EC%B6%9C%20%EC%8B%A4%ED%8C%A8.PNG">
측면 얼굴과 어두운 사진에서는 잘 검출이 안되는거 같음.

### 참고 사이트
https://www.murtazahassan.com/courses/opencv-projects/lesson/lesson-6/
