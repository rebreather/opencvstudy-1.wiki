##### [참고 사이트 : https://machine-geon.tistory.com/43](https://machine-geon.tistory.com/43)
### 1. python opencv 라이브러리 설치방법
[아나콘다 설치](https://needjarvis.tistory.com/563)
1. 아나콘다 프롬트를 열어줍니다.
2. pip install opencv-python 을 입력 하여 다운로드해줍니다. <img width="500" src="https://github.com/Agratos/opencv-study-group1/blob/main/Images/python-opencv%EC%84%A4%EC%B9%981.PNG">
3. pip install opencv-contrib-python 을 입력하여 다운로드해줍니다. <img width="500" src="https://github.com/Agratos/opencv-study-group1/blob/main/Images/python-opencv%EC%84%A4%EC%B9%981.PNG">
4. python을 열어서 확인해 줍니다. 버전이 나온다면 설치가 완료 되었습니다.
```
import cv2
print(cv2.__version__)
```

### 2. JupyterNotebook으로 image 출력하기
1. JupyterNotebook은 python을 좀 더 편하게 사용할 수 있습니다. 아나콘다를 설치하셨다면 자동으로 설치가 되어 있습니다.
2. JupyetNotebook을 연다음에 New 버튼에서 python을 선택해 줍니다 그런 다음 아래의 코드와 같이 입력을 해줍니다.
```
import cv2

img_test = "test.jpg" // 상대경로
img_text = "D:\Jupyter\test.jpg"   // 절대 경로 


img = cv2.imread(img_test) // 이미지를 읽는 imread 함수

cv2.imshow('test img', img) //이미지를 보여주는 imshow함수

cv2.waitKey(0)
cv2.destroyAllWindows()
```
### 3. 결과 화면
<img width="500" src="https://github.com/Agratos/opencv-study-group1/blob/main/Images/python-opencv%EC%9D%B4%EB%AF%B8%EC%A7%80%EC%B6%9C%EB%A0%A5.PNG">

### 4. JupyterNotebook 설정(크롬 시작, 시작경로)
#### 크롬 설정
1. Anacond의 프롬트를 연다음 아래의 코드를 입력해줍니다
```
jupyter notebook --generate-config
```
2. 설치가 완료 되었다면 jupyer_notebook_config.py 가 생성 됩니다. 메모장이나 notepad++로 열어줍니다.
3. 파일 검색창에 chorem.exe 를 검색 한후 위치를 복사해줍니다.
4. jupyter_notebook_config.py 에서 ctrl+f 를 눌른후 c.NotebookApp.browser를 찾습니다.
5. 복사한 주소를 붙여 넣어줍니다. 단 \ -> / 로 바꾸어주어야 합니다. 마지막으로 뒤에다가 %s 를 붙여줍니다.
```
c.NotebookApp.browser ='C:/Program Files/Google/Chrome/Application/chrome.exe %s'
```
#### 주피터 시작경로 바꾸기
1. jupyter_notebook_config.py에서 c.NotebookApp.notebook_dir = '' 에다가 원하는 기본 경로를 넣어줍니다.
2. Jupyter Notebook 속성 창을 연다음에 아래와 같이 표시한 곳을 지워줍니다. <img width="500" src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FbGtejW%2FbtqFN2c9QX4%2F4Zz4vrkHqWPWJeblfDH4Ak%2Fimg.jpg">
3. 주피터 노트북을 실행 시키면 시작 경로가 바뀐것을 볼수 있습니다. <img width="300" src="https://github.com/Agratos/opencv-study-group1/blob/main/Images/jupyter%EC%8B%9C%EC%9E%91%EA%B2%BD%EB%A1%9C1.PNG"> <img width="500" src="https://github.com/Agratos/opencv-study-group1/blob/main/Images/jupyter%EC%8B%9C%EC%9E%91%EA%B2%BD%EB%A1%9C2.PNG">
