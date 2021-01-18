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

### 3) 키보드 라벨링(글자말고 버튼만)
이미지를 불러와 그레이 스케일로 변환 후, 이진화하여 바이너리 이미지로 변환한다. 바이너리 이미지로부터 컨투어를 검출하여 도형을 구성하는 컨투어를 직선으로 근사화 시킨 후, 근사화된 엣지의 개수로 어떤 도형인지 인식하여 컨투어 내부에 해당 도형을 적어준다.
```
import cv2 as cv


def setLabel(image, str, contour):

    (text_width, text_height), baseline = cv.getTextSize(str, 
        cv.FONT_HERSHEY_SIMPLEX, 0.7, 1)

    x,y,width,height = cv.boundingRect(contour)

    pt_x = x + int((width-text_width)/2)
    pt_y = y + int((height + text_height)/2)

    cv.rectangle(image, (pt_x, pt_y+baseline), 
        (pt_x+text_width, pt_y-text_height), (200,200,200), cv.FILLED)
    cv.putText(image, str, (pt_x, pt_y), cv.FONT_HERSHEY_SIMPLEX, 
        0.7, (0,0,0), 1, 8)


img_color = cv.imread('test.jpeg', cv.IMREAD_COLOR)
img_gray = cv.cvtColor(img_color, cv.COLOR_BGR2GRAY)


ret,img_binary = cv.threshold(img_gray, 50, 255, 
    cv.THRESH_BINARY_INV|cv.THRESH_OTSU)
cv.imshow('binary', img_binary)


contours, hierarchy = cv.findContours(img_binary, cv.RETR_EXTERNAL,
        cv.CHAIN_APPROX_SIMPLE)

for cnt in contours:

    epsilon = 0.005 * cv.arcLength(cnt, True)
    approx = cv.approxPolyDP(cnt, epsilon, True)


    size = len(approx)
    cv.line(img_color, tuple(approx[0][0]), tuple(approx[size-1][0]), 
        (0, 255, 0), 3)
    for k in range(size-1):
        cv.line(img_color, tuple(approx[k][0]), tuple(approx[k+1][0]), 
            (0, 255, 0), 3)


    if cv.isContourConvex(approx):
        if size == 3:
            setLabel(img_color, "triangle", cnt)
        elif size == 4:
            setLabel(img_color, "rectangle", cnt)
        elif size == 5:
            setLabel(img_color, "pentagon", cnt)
        elif size == 6:
            setLabel(img_color, "hexagon", cnt)
        elif size == 8:
            setLabel(img_color, "octagon", cnt)
        elif size == 10:
            setLabel(img_color, "decagon", cnt)
        else:
            setLabel(img_color, str(size), cnt)
    else:
        setLabel(img_color, str(size), cnt)


cv.imshow('result', img_color)
cv.waitKey(0)
```
![Python 키보드 라벨링](https://github.com/rebreather/opencvstudy-1/blob/main/Images/%ED%82%A4%EB%B3%B4%EB%93%9C%20%EB%9D%BC%EB%B2%A8%EB%A7%81%20%ED%8C%8C%EC%9D%B4%EC%8D%AC.PNG)