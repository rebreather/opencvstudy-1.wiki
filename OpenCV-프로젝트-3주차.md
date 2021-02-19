### ✔ 3단계: 랜드마크한 얼굴에 넘버링 하기, 원하는 부분 추출해내기
```
import cv2
import numpy as np
import dlib
 

detector = dlib.get_frontal_face_detector() #dlib 라이브러리에서 get_frontal_face_detector () 함수를 사용
predictor = dlib.shape_predictor("shape_predictor_68_face_landmarks.dat") #랜드 마크를 찾기 위해서 필요함

def createBox(img,points,scale=5):
    bbox = cv2.boundingRect(points)
    x,y,w,h = bbox
    imgCrop = img[y:y+h, x:x+w] # 넘버링된 얼굴 부위를 img[]안에 숫자 범위로 이미지를 자를 수 있음
    imgCrop = cv2.resize(imgCrop,(0,0),None,scale,scale)
    return imgCrop


img = cv2.imread('blackpink.jpg')
img = cv2.resize(img,(0,0),None,0.4,0.4)
imgOriginal = img.copy()

imgGray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY) #먼저 모델 사진을 그레이스케일로 바꾸고
faces = detector(imgGray) #얼굴을 감지한다.
 
if len(faces) == 0:
    print('the list is empty', datetime.now().strftime("%Y-%m-%d %H:%M:%S"))
else:
    face = faces[1] #괄호 안에 숫자를 바꾸면서 추출 할 얼굴을 고를 수 있음
    x1,y1 = face.left(),face.top()
    x2,y2 = face.right(),face.bottom() #직사각형에 대한 꼭지점
    imgOriginal=cv2.rectangle(img, (x1, y1), (x2, y2), (0, 255, 0), 1)
    landmarks = predictor(imgGray,face)
    myPoints = []

    for n in range(68):
        x = landmarks.part(n).x
        y = landmarks.part(n).y
        myPoints.append([x,y])
        cv2.circle(imgOriginal,(x,y),2,(50,50,155),cv2.FILLED)
                               #중심점, 원 크기, 컬러
        cv2.putText(imgOriginal,str(n),(x,y-10),cv2.FONT_HERSHEY_COMPLEX_SMALL,0.4,(0,0,255),1)
                                                                             #숫자크기, 색, 숫자 두께
    myPoints = np.array(myPoints)
    #imgLeftEye = createBox(img, myPoints[36:42],3)   # 숫자 3은 잘린 사진의 스케일
    imgLips = createBox(img, myPoints[48:61]) #입술이 숫자 48부터 61까지임.
    cv2.imshow('Lip', imgLips)

    print(myPoints)

cv2.imshow("Originial", imgOriginal)
cv2.waitKey(0)
```
### 넘버링 결과 화면
처음엔 모든 얼굴이 다 인식되어서 넘버링이 되었으나 원하는 얼굴만 인식, 넘버링 가능해짐
![전체인식](https://github.com/rebreather/opencvstudy-1/blob/main/%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8%20%EC%9D%B4%EB%AF%B8%EC%A7%80/%EC%A0%84%EC%B2%B4%20%EC%9D%B8%EC%8B%9D%2C%20%EB%84%98%EB%B2%84%EB%A7%81.png)
![부분인식](https://github.com/rebreather/opencvstudy-1/blob/main/%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8%20%EC%9D%B4%EB%AF%B8%EC%A7%80/%EB%B6%80%EB%B6%84%20%EC%9D%B8%EC%8B%9D%2C%20%EB%84%98%EB%B2%84%EB%A7%81.png)

### 추출 결과 화면
![추출](https://github.com/rebreather/opencvstudy-1/blob/main/%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8%20%EC%9D%B4%EB%AF%B8%EC%A7%80/%EB%8B%A8%EC%B2%B4%EC%9E%85%EC%88%A0%EC%B6%94%EC%B6%9C2.png)
![추출2](https://github.com/rebreather/opencvstudy-1/blob/main/%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8%20%EC%9D%B4%EB%AF%B8%EC%A7%80/%EB%8B%A8%EC%B2%B4%EC%9E%85%EC%88%A0%EC%B6%94%EC%B6%9C1.png)

### 참조 링크
[얼굴셀렉코드](https://stackoverflow.com/questions/55569381/select-first-face-opencv-detectmultiscale-with-python)
[참조](https://www.murtazahassan.com/courses/opencv-projects/lesson/lesson-6/)