### ✔ 2단계 얼굴 랜드 마크
```
import cv2
import numpy as np
import dlib
 
img = cv2.imread('1.jpg')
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

    for n in range(68):
        x = landmarks.part(n).x
        y = landmarks.part(n).y
        cv2.circle(imgOriginal,(x,y),3,(50,50,255),cv2.FILLED)
                               #중심점, 원 크기, 컬러

cv2.imshow("Originial", imgOriginal)
cv2.waitKey(0)
```
### 얼굴 랜드마크
<img width="330" height="310" src="https://github.com/rebreather/opencvstudy-1/blob/main/%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8%20%EC%9D%B4%EB%AF%B8%EC%A7%80/%EC%96%B4%EB%B2%A4%EC%A0%B8%EC%8A%A4%20%EC%96%BC%EA%B5%B4%20%EB%9E%9C%EB%93%9C%EB%A7%88%ED%81%AC.PNG">
<img width="300" height="320" src="https://github.com/rebreather/opencvstudy-1/blob/main/%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8%20%EC%9D%B4%EB%AF%B8%EC%A7%80/%EC%97%AC%EC%9E%90%20%EC%97%B0%EC%98%88%EC%9D%B8%20%EC%96%BC%EA%B5%B4%20%EB%9E%9C%EB%93%9C%EB%A7%88%ED%81%AC.PNG">

### 참고 링크
https://www.murtazahassan.com/courses/opencv-projects/lesson/lesson-6/