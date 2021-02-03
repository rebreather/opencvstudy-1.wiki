### ✔ 프로젝트 제목 
#### 

### ✔ 프로젝트 이유
인스타그램이나 틱톡, 셀카 앱에서 사진이나 영상을 찍을 때 우리가 원하는 특수효과를 넣을 수 있는 원리를 이해하고
다양한 알고리즘으로 직접 여러 효과를 적용할 수 있도록 함

### ✔ 프로젝트 구체 목표
1. 밝은 사진에서 얼굴 윤곽과 입술라인 정확히 검출
2. 입술 색만 바꾸는게 아니라 다른 부위를 인식해서 다양한 스티커 효과를 넣을 수 있게 함

### ✔ 주 별 목표
#### 1주차 : 라이브러리 설치, 여러가지 인물 사진을 이용해서 얼굴 랜드마크 하기.
#### 2주차 : 입술 인식해서 색깔 넣어보기, +@
#### 3주차 : 얼굴에 스티커 효과 씌우기(사진)
#### 4주차 : 웹캠을 이용해 얼굴 인식해서 스티커 효과 씌우기

####


### ✔ -페이스 필터 (입술 색칠하기)
프로젝트를 진행하려면 Dlib가 필요하다. Dlib는 기계 학습 알고리즘과 실제 문제를 해결하기 위해 C ++로 복잡한 소프트웨어를 만드는 도구가 포함 된 최신 C ++ 툴킷이다. 로봇 공학, 임베디드 장치, 휴대폰 및 대규모 고성능 컴퓨팅 환경을 포함한 광범위한 영역에서 산업 및 학계 모두에서 사용된다. Dlib의 오픈 소스 라이선스를 사용하면 모든 애플리케이션에서 무료로 사용할 수 있다. 이 프로젝트에선 Dlib를 사용하여 얼굴을 감지하고 이미지에서 다른 얼굴 랜드 마크를 찾을 수 있다.

#### dlib 라이브러리에서 get_frontal_face_detector()함수를 사용해 얼굴을 감지

<img width="250" height="250" src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FtgAHj%2FbtqU3pEbyNX%2FkhI2OGf9Dibqah6enlNdZk%2Fimg.jpg">

#### 감지된 얼굴에서 얼굴 랜드 마크 찾기
dlib 라이브러리에서 predictor class를 사용한다. 객체의 아웃라인에 위치하는 일련의 점의 위치들을 출력한다. 또 포인트 번호를 매길 수 있다.

<img width="250" height="250" src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FbmLH0z%2FbtqUYfoZvhN%2FCe08ssw8yFfyMGYGfCkPn1%2Fimg.jpg"> <img width="250" height="250" src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FbAOarM%2FbtqUZvx7dd1%2FeqHGSHuMsUvP1gGjy6oeJK%2Fimg.jpg">

#### 얼굴 특징을 별도의 이미지로 잘라내기
<img width="250" height="65" src="https://www.murtazahassan.com/wp-content/uploads/2020/05/RE5.jpg"> <img width="250" height="65" src="https://www.murtazahassan.com/wp-content/uploads/2020/05/FaceDetected-6.jpg">
#### 잘라낸 부분에 대해 마스크 이미지를 만든다.
opencv의 fillPoly 함수를 이용하여 검은색 배경에 흰색으로 잘라낸 부분에 대한(입술) 형태를 그린다.
<img width="250" height="250" src="https://www.murtazahassan.com/wp-content/uploads/2020/05/Mask-3.jpg">

#### 입술 채색

<img width="250" height="250" src="https://www.murtazahassan.com/wp-content/uploads/2020/05/MaskBlack-7.jpg"> <img width="250" height="250" src="https://www.murtazahassan.com/wp-content/uploads/2020/05/Capture.png"> 

### 사진이나 웹캠을 이용해 얼굴에 인스타그램 필터 넣기
<img width="400" height="250" src="https://miro.medium.com/max/1050/1*ipTh73vPN9r0K2qgq0mWhw.png"> <img width="400" height="250" src="https://miro.medium.com/max/1050/1*agaowzal6tEMCzIo1JwAUQ.png">


참조 : https://towardsdatascience.com/how-to-make-your-own-instagram-filter-with-facial-recognition-from-scratch-using-python-d3a42029e65b
https://www.murtazahassan.com/courses/opencv-projects/lesson/lesson-6/