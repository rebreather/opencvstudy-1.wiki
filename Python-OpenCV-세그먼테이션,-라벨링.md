##### 참고 서적 : 알짜배기 예제로 배우는 OpenCV (이정주 지음)
### 세그먼테이션, 라벨링이란
1) 이진화 영상으로 바꾼 후 각 흰색 영영을 구분하기 위해 영역마다 번호를 부여하는 것
2) OpenCV에서는 라벨링을 위해 connectedComponentsWithStats 함수를 사용
```
import cv2 as cv

img_color = cv.imread("label.jpg",1)
img_gray = cv.imread("label.jpg",0)
cv.imshow("result",img_gray)
cv.waitKey(0)

## 에지를 검출, 검출된 에지만 흰색이 됩니다.
img_edge = cv.Canny(img_gray,50,150)
cv.imshow("result",img_edge)
cv.waitKey(0)

## 관심 물체가 흰색이 되어야 하므로 반전 시킵니다.
img_edge = cv.bitwise_not(img_edge)
cv.imshow("result",img_edge)
cv.waitKey(0)

## 컨두어를 찾아서 회곽선을 보강 합니다.
contours = cv.findContours(img_edge.copy(), cv.RETR_LIST, cv.CHAIN_APPROX_SIMPLE)
cv.drawContours(img_edge, contours[0],-1,(0,0,0),1)
cv.imshow("result", img_edge)
cv.waitKey(0)

## 흰색 영역에 대해 라벨링을 합니다
nlabels,labels,stats,centroids = cv.connectedComponentsWithStats(img_edge)\

for i in range(nlabels):
    ##배경을 제외시킵니다.
    if i < 2:
        continue
    ## 흰색 영역의 크기, 중심 좌표, 외각 사각형에 대한 정볼르 가져옵니다.
    area = stats[i,cv.CC_STAT_AREA]
    center_x = int(centroids[i,0])
    center_y = int(centroids[i,1])
    left = stats[i,cv.CC_STAT_LEFT]
    top = stats[i,cv.CC_STAT_TOP]
    width = stats[i,cv.CC_STAT_WIDTH]
    height = stats[i,cv.CC_STAT_HEIGHT]
    
    ## 영역의 크기가 50 이상인 경우
    ## 해당 영역에 다음과 같은 정보를 표시합니다.
    if area > 50:
        ## 영역 외각에 사각형을 그립니다.
        cv.rectangle(img_color,(left,top),(left+width,top+height),(0,0,255),1)

        ## 영역의 중심 좌표에 원을 그립니다.
        cv.circle(img_color,(center_x,center_y),5,(255,0,0),1)

        ## 라벨 번호를 표시합니다.
        cv.putText(img_color,str(i),(left+20,top+20),cv.FONT_HERSHEY_SIMPLEX,1,(255,0,0),2);
    
## 결과창
cv.imshow("result",img_color)
cv.waitKey(0)
```
<img width="500" src="https://github.com/Agratos/opencv-study-group1/blob/main/Images/labeling.PNG">