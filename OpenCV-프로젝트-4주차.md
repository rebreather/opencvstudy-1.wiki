### ✔ 4주차 : 추출한 얼굴 부위를 저장하기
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

    cv2.imwrite(str(w) + str(h) + '_faces.jpg', imgCrop) #크롭된 이미지를 저장함

    return imgCrop


img = cv2.imread('blackpink.jpg')
img = cv2.resize(img,(0,0),None,0.4,0.4)
imgOriginal = img.copy()

imgGray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY) #먼저 모델 사진을 그레이스케일로 바꾸고
faces = detector(imgGray) #얼굴을 감지한다.
 
if len(faces) == 0:
    print('the list is empty', datetime.now().strftime("%Y-%m-%d %H:%M:%S"))
else:
    face = faces[2] #괄호 안에 숫자를 바꾸면서 추출 할 얼굴을 고를 수 있음
    x1,y1 = face.left(),face.top()
    x2,y2 = face.right(),face.bottom() #직사각형에 대한 꼭지점
    imgOriginal=cv2.rectangle(img, (x1, y1), (x2, y2), (0, 255, 0), 1)
    landmarks = predictor(imgGray,face)
    myPoints = []

    for n in range(68):
        x = landmarks.part(n).x
        y = landmarks.part(n).y
        myPoints.append([x,y])
        #cv2.circle(imgOriginal,(x,y),2,(50,50,155),cv2.FILLED)
                               #중심점, 원 크기, 컬러
        #cv2.putText(imgOriginal,str(n),(x,y-10),cv2.FONT_HERSHEY_COMPLEX_SMALL,0.4,(0,0,255),1)
                                                                             #숫자크기, 색, 숫자 두께
    myPoints = np.array(myPoints)
    #imgLeftEye = createBox(img, myPoints[36:42],3)   # 숫자 3은 잘린 사진의 스케일
    imgLips = createBox(img, myPoints[48:61])    
    cv2.imshow('Lip', imgLips)    
    print(myPoints)


cv2.imshow("Originial", imgOriginal)
cv2.waitKey(0)
```

### 결과 화면
![이미지 생성](https://github.com/rebreather/opencvstudy-1/blob/main/%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8%20%EC%9D%B4%EB%AF%B8%EC%A7%80/%EC%9D%B4%EB%AF%B8%EC%A7%80%20%EC%83%9D%EC%84%B1%EB%90%A8.PNG)
![이미지 저장 ](https://github.com/rebreather/opencvstudy-1/blob/main/%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8%20%EC%9D%B4%EB%AF%B8%EC%A7%80/%EC%9D%B4%EB%AF%B8%EC%A7%80%20%EC%A0%80%EC%9E%A5.PNG)

### 참조 링크
[이미지 저장 참조](https://www.digitalocean.com/community/tutorials/how-to-detect-and-extract-faces-from-an-image-with-opencv-and-python)