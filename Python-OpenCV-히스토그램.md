##### 참고 서적 : 알짜배기 예제로 배우는 OpenCV (이정주 지음)
### 히스토그램이란
1. 이미지를 구성하는 픽셀값 분포에 대한 그래프
2. X 축은 픽셀값으로 0~255 사이, Y 축은 이미지에 해당하는 픽셀값을 가진 픽셀의 개수
3. 히스토그램은 왼쪽에는 가장 어두운 검은 픽셀, 오른쪽으로 갈수록 밝은 픽셀
4. 히스토그램을 보면 이미지의 빛의 노출 상태를 알 수 있습니다.

### 히스토그램 고려할 2가지 파라미터
1. 픽셀 강도 범위
2. 막대의 범위

### calcHist : OpenCV에서 히스토그램을 위한 함수
hist = cv.calcHist(images, channels, mask, histSize, ranges[,hist[,accumulate]])
1. images : uint8 or float32 타입 사용
2. channels : 히스토그램을 계산할 채널의 인덱스(컬러:3, 흑백:1)
3. mask : 마스크 이미지, 전체 이미지에 대한 히스토그램을 구할 거라면 None or Mat()사용, 일부분에 대한 히스토그램을 구하려고 한다면 마스크 이미지를 생성하여 제공 해야 합니다.
4. histSize : 계산할 히스토그램 막대(BIN)의 개수
5. ranges : 히스토그램을 계산할 범위

### 컬러 히스토그램
```
import cv2 as cv
import numpy as np

src = cv.imread("test.jpg", cv.IMREAD_COLOR)
bgr_planes = cv.split(src) ## rgb 채널로 분리

histSize = 256 ## 픽셀값이 0 ~ 255 
histRange = (0,256) ## 0 ~ 255 (256은 포함 x)

accumulate = False ## 히스토그램 막대크기가 똑같고 처음 시작시 히스토그램이 비어있도록

## B, G, R 채널 별로 히스토그램을 계산
b_hist = cv.calcHist(bgr_planes,[0],None,[histSize],histRange,accumulate=accumulate) ## 파란색
g_hist = cv.calcHist(bgr_planes,[1],None,[histSize],histRange,accumulate=accumulate) ## 초록색
r_hist = cv.calcHist(bgr_planes,[2],None,[histSize],histRange,accumulate=accumulate) ## 빨간색

## 히스토오그램을 보여줄 이미지를 생성
hist_w = 256*3
hist_h = 400
histImage = np.zeros((hist_h,hist_w,3),dtype=np.uint8) ## 높이,널비,3개,타입은 unit8

## 히스토그램을 정규화
cv.normalize(b_hist,b_hist,alpha=0,beta=hist_h,norm_type=cv.NORM_MINMAX)
cv.normalize(g_hist,g_hist,alpha=0,beta=hist_h,norm_type=cv.NORM_MINMAX)
cv.normalize(r_hist,r_hist,alpha=0,beta=hist_h,norm_type=cv.NORM_MINMAX)

## 히스토그램을 그리기
for i in range(0,histSize):
    cv.line(histImage,(i,hist_h-int(np.round(b_hist[i]))),(i,hist_h-0),(255,0,0),thickness=2) ## 파란색
    cv.line(histImage, (i+256,hist_h-int(np.round(g_hist[i-1]))),(i+256,hist_h-0),(0,255,0),thickness=2) ## 초록색
    cv.line(histImage,(i+256*2,hist_h-int(np.round(r_hist[i-1]))),(i+256*2,hist_h-0),(0,0,255),thickness=2) ## 빨간색
    
## 결과화면 보여주기
cv.imshow('Source Image', src)
cv.imshow('Histogram', histImage)
cv.waitKey()
```

### 결과 화면
![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FbkiJFV%2FbtqSScNFFPp%2FbwYhabflNZtjws3yGxazyK%2Fimg.png)

### 흑백 히스토그램
```
import cv2 as cv
import numpy as np

src= cv.imread("test.jpg", cv.IMREAD_GRAYSCALE) ## 흑백으로 불러오기

histSize = 256 ## 픽셀값이 0 ~ 255 
histRange = (0,256) ## 0 ~ 255 (256은 포함 x)
accumulate = False ## 히스토그램 막대크기가 똑같고 처음 시작시 히스토그램이 비어있도록

## 히스토그램 계산
gray_hist = cv.calcHist([src], [0] ,None, [histSize], histRange, accumulate=accumulate) 

## 히스토그램을 보여줄 이미지 생성
hist_w = 256
host_h = 400
histImage = np.zeros((hist_h,hist_w,1),dtype=np.uint8) ## 1개 그래프

## 히스토그램 정규화
cv.normalize(gray_hist, gray_hist, alpha=0, beta=hist_h, norm_type=cv.NORM_MINMAX)

## 히스토그램 그리기
for i in range(0,histSize) :
    cv.line(histImage,(i,hist_h-int(np.round(gray_hist[i]))), (i,hist_h-0), (255,255,255), thickness=2)
    
## 결과화면 보여주기
cv.imshow('Source Image', src)
cv.imshow('Histogram', histImage)
cv.waitKey()
```
### 결과화면
![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FYN1Pn%2FbtqSELkhFYi%2FVSKcKKU3Bkg5XHnRVgSus0%2Fimg.png)

### 히스토그램 평활화
1. 밝기를 비슷하게 만들어준다
2. 빛의 밝기를 조절 (밝음->어둡게, 어두움->밝게)
```
import cv2 as cv
import numpy as np

def draw_histogram(img):
    hist_h = img.shape[0]
    hist_w = 256
    img_histogram1 = np.zeros((hist_h,hist_w,1), dtype=np.uint8)
    
    ## 히스토그램 계산
    histSize = 256 ## 픽셀값이 0 ~ 255 
    histRange = (0,256) ## 0 ~ 255 (256은 포함 x)
    accumulate = False ## 히스토그램 막대크기가 똑같고 처음 시작시 히스토그램이 비어있도록
    hist_item = cv.calcHist([img],[0],None,[histSize],histRange,accumulate=accumulate)

    cv.normalize(hist_item, hist_item, alpha=0, beta=hist_h, norm_type=cv.NORM_MINMAX)

    for i in range(0,histSize):
        cv.line(img_histogram1,(i,hist_h-int(np.round(hist_item[i]))), (i,hist_h), (255,255,255))

    ## 누적 히스토그램을 그릴 이미지 생성
    img_histogram2 = np.zeros((hist_h,hist_w,1), dtype=np.uint8)
    
    ## 누적 히스토그램을 계산하여 그리기
    c_hist = np.zeros(hist_item.shape, dtype=hist_item.dtype)
    
    c_hist[0] = hist_item[0]
    for i in range(1,hist_item.shape[0]):
        c_hist[i] = hist_item[i] + c_hist[i-1]
        
    cv.normalize(c_hist, c_hist, alpha=0, beta=hist_h, norm_type=cv.NORM_MINMAX)
    
    for i in range(1,histSize):
        pts = []
        pts.append((i,hist_h-np.round(c_hist[i])))
        pts.append(((i-1),hist_h-np.round(c_hist[i-1])))
        pts = np.array(pts)
        pts = np.int32(pts)
        cv.polylines(img_histogram2,[pts],False,(255,255,255))
        
    result = cv.hconcat((img_histogram1,img_histogram2))
    
    return result


img_gray = cv.imread("test.jpg", 0)
img_histo1 = draw_histogram(img_gray)

result1 = cv.hconcat((img_gray, img_histo1))

cv.imshow("restul1", result1)

## 히스토그램 평활화 적용후 히스토그램
img_equ = cv.equalizeHist(img_gray)
img_histo2 = draw_histogram(img_equ)
result2 = cv.hconcat((img_equ, img_histo2))
cv.imshow("result2", result2)
cv.waitKey(0)
cv.destroyAllWindows()
```

### 결과 화면
![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FbzsliI%2FbtqSIYDn6PG%2FfbcshlV87o1f1GFOmYGHPk%2Fimg.png)