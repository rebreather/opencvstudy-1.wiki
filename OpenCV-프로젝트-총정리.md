### ✔ 프로젝트 제목 
#### opencv를 이용한 페이스 필터

### ✔ 프로젝트 이유
인스타그램이나 틱톡, 셀카 앱에서 사진이나 영상을 찍을 때 우리가 원하는 특수효과를 넣을 수 있는 원리를 이해하고
다양한 알고리즘으로 직접 여러 효과를 적용할 수 있도록 함

### ✔ 프로젝트 목표
* 1주차 - 라이브러리 설치, 다양한 얼굴 엣지 검출(노인, 어린이, 어두운사진에서 etc)
* 2주차 - 얼굴 랜드마크
* 3주차 - 랜드마크한 얼굴에 넘버링
* 4주차 - 입술 필터 + 스티커 씌우기 -> 추출한 얼굴 부위를 저장함 (변경)

  
### ✨ 1주차 : 라이브러리 설치, 다양한 얼굴 엣지 검출(노인, 어린이, 어두운사진에서 etc)
-----
1. dlib 설치
2. dlib 라이브러리에서 get_frontal_face_detector () 함수를 사용 -> 얼굴을 감지하기 위함


#### 얼굴 인식
<img width="270" height="310" src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2Fx5pqn%2FbtqVCcSIaO5%2FDWnKkxebAEOGARgH4Yeevk%2Fimg.png">
<img width="400" height="230" src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FbsyJo1%2FbtqVzRnWNgv%2FmyTr5MYy5ttkKDyJGcrw01%2Fimg.png">
<img width="270" height="230" src="https://github.com/rebreather/opencvstudy-1/blob/main/%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8%20%EC%9D%B4%EB%AF%B8%EC%A7%80/%EC%96%B4%EB%B2%A4%EC%A0%B8%EC%8A%A4%20%EC%96%BC%EA%B5%B4%20%EA%B2%80%EC%B6%9C.PNG">


#### 얼굴 인식 실패
##### 측면 얼굴과 어두운 사진에서는 검출 되지 않음.
<img width="250" height="250" src="https://github.com/rebreather/opencvstudy-1/blob/main/%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8%20%EC%9D%B4%EB%AF%B8%EC%A7%80/%ED%95%A0%EB%A8%B8%EB%8B%88%20%EC%96%BC%EA%B5%B4%20%EA%B2%80%EC%B6%9C%20%EC%8B%A4%ED%8C%A8.PNG">
<img width="250" height="330" src="https://github.com/rebreather/opencvstudy-1/blob/main/%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8%20%EC%9D%B4%EB%AF%B8%EC%A7%80/%EC%8A%A4%EC%9C%84%ED%8A%B8%ED%99%88%20%ED%8F%AC%EC%8A%A4%ED%84%B0%20%EC%96%BC%EA%B5%B4%20%EA%B2%80%EC%B6%9C%20%EC%8B%A4%ED%8C%A8.PNG">


### ✨ 2주차 - 얼굴 랜드마크
-----
1. shape_predictor 함수를 사용
2. shape_predictor_68_face_landmarks.dat 파일 다운-> 랜드 마크를 찾기 위해서 필요함

#### 얼굴 랜드마크
<img width="330" height="310" src="https://github.com/rebreather/opencvstudy-1/blob/main/%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8%20%EC%9D%B4%EB%AF%B8%EC%A7%80/%EC%96%B4%EB%B2%A4%EC%A0%B8%EC%8A%A4%20%EC%96%BC%EA%B5%B4%20%EB%9E%9C%EB%93%9C%EB%A7%88%ED%81%AC.PNG">
<img width="300" height="320" src="https://github.com/rebreather/opencvstudy-1/blob/main/%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8%20%EC%9D%B4%EB%AF%B8%EC%A7%80/%EC%97%AC%EC%9E%90%20%EC%97%B0%EC%98%88%EC%9D%B8%20%EC%96%BC%EA%B5%B4%20%EB%9E%9C%EB%93%9C%EB%A7%88%ED%81%AC.PNG">


### ✨ 3주차 - 얼굴 넘버링 하고 원하는 부분 추출해내기
-----
1.  랜드마크 한 얼굴에 넘버링을 함( 부위별로 숫자가 할당, 0부터 67까지)
2. 턱선 = 0 ~ 16, 왼쪽 눈썹 = 17 ~ 21, 오른쪽 눈썹 = 22 ~ 26, 코 = 27 ~ 35, 왼쪽 눈 = 36 ~ 41, 오른쪽 눈 = 42 ~ 47, 입술 라인 = 48 ~ 60, 입술 안쪽 = 61~67
3. 

#### 넘버링 결과 화면
처음엔 모든 얼굴이 다 인식되어서 넘버링이 되었으나 원하는 얼굴만 인식, 넘버링 가능해짐
![전체인식](https://github.com/rebreather/opencvstudy-1/blob/main/%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8%20%EC%9D%B4%EB%AF%B8%EC%A7%80/%EC%A0%84%EC%B2%B4%20%EC%9D%B8%EC%8B%9D%2C%20%EB%84%98%EB%B2%84%EB%A7%81.png)
![부분인식](https://github.com/rebreather/opencvstudy-1/blob/main/%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8%20%EC%9D%B4%EB%AF%B8%EC%A7%80/%EB%B6%80%EB%B6%84%20%EC%9D%B8%EC%8B%9D%2C%20%EB%84%98%EB%B2%84%EB%A7%81.png)

#### 추출 결과 화면
![추출](https://github.com/rebreather/opencvstudy-1/blob/main/%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8%20%EC%9D%B4%EB%AF%B8%EC%A7%80/%EB%8B%A8%EC%B2%B4%EC%9E%85%EC%88%A0%EC%B6%94%EC%B6%9C2.png)
![추출2](https://github.com/rebreather/opencvstudy-1/blob/main/%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8%20%EC%9D%B4%EB%AF%B8%EC%A7%80/%EB%8B%A8%EC%B2%B4%EC%9E%85%EC%88%A0%EC%B6%94%EC%B6%9C1.png)


### ✨ 4주차 - 추출한 얼굴 부위 저장
-----
- 원하는 부분을 잘라낸 사진을 imwrite 함수를 이용해 저장 

#### 결과 화면
![이미지 생성](https://github.com/rebreather/opencvstudy-1/blob/main/%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8%20%EC%9D%B4%EB%AF%B8%EC%A7%80/%EC%9D%B4%EB%AF%B8%EC%A7%80%20%EC%83%9D%EC%84%B1%EB%90%A8.PNG)
![이미지 저장 ](https://github.com/rebreather/opencvstudy-1/blob/main/%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8%20%EC%9D%B4%EB%AF%B8%EC%A7%80/%EC%9D%B4%EB%AF%B8%EC%A7%80%20%EC%A0%80%EC%9E%A5.PNG)

### 최종 코드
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
