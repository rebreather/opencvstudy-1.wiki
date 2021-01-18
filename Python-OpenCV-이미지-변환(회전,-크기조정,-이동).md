##### 참고 서적 : 알짜배기 예제로 배우는 OpenCV (이정주 지음)
### 1) 회전
getRotationMatrix2D 함수를 사용하여 회전 행렬을 생성하고 warpAffine함수를 사용하여 이미지에 회전 변환을 적용한다.
```
import cv2

img_color = cv2.imread('cat.jpg')
cv2.imshow("color", img_color)


height, width = img_color.shape[:2]

#이미지 중앙을 중신으로 반시계 방향 45도 회전 시키는 행렬 생성
M = cv2.getRotationMatrix2D((width/2.0, height/2.0), #g회전 할 때 중심점
45, #회전각도(양수면 반시계, 음수면 시계방향)
1)  #이미지 배율

#회전 행렬 M을 이미지 img_color에 적용함.
img_rotated = cv2.warpAffine(img_color, M, (width, height))

cv2.imshow("rotation", img_rotated)
cv2.waitKey(0)


cv2.destroyAllWindows()
```

![회전](https://user-images.githubusercontent.com/63354931/104878206-dd73f100-599e-11eb-98e6-48e6f9320101.PNG)

### 2) 크기조정
이미지의 크기를 원래 크기보다 크게, 또는 작게 만드는 변환
```
import cv2 as cv



img_color = cv.imread('cat.jpg')
cv.imshow("original", img_color)

#fx, fy를 사용하여 이미지 확대 및 축소 비율을 적을 수 있음.
#여기선 2배 확대, 이미지 확대시에는 보간법으로 INTER_CUBIC을 권장함.
img_result = cv.resize(img_color, None, fx=2, fy=2, 
    interpolation = cv.INTER_CUBIC)
cv.imshow("x2 INTER_CUBIC", img_result)

#너비와 높이를 3배 확대
height, width = img_color.shape[:2]
img_result = cv.resize(img_color, (3*width, 3*height), 
    interpolation = cv.INTER_LINEAR )
cv.imshow("x3 INTER_LINEAR", img_result)

#너비와 높이를 0.5배로 줄임
img_result = cv.resize(img_color, None, fx=0.5, fy=0.5, interpolation = cv.INTER_AREA)
cv.imshow("x0.5 INTER_AREA", img_result)


cv.waitKey(0)
cv.destroyAllWindows()
```

![크기조정](https://user-images.githubusercontent.com/63354931/104878313-08f6db80-599f-11eb-8d54-48c90eb36484.PNG)

### 3)이동 
이미지의 모든 점을 같은 방향으로 같은 거리로 이동시키는 변환.
이동 행렬을 작성한 후, warpAffine함수를 사용하여 이미지에 적용함.
```
import cv2 as cv
import numpy as np


img_color = cv.imread('cat.jpg')
cv.imshow("original", img_color)


height, width = img_color.shape[:2]


M = np.float32([[1, 0, 100], [0, 1, 50]]) 

 
img_translation = cv.warpAffine(img_color, M, (width,height))

cv.imshow("translation", img_translation)


cv.waitKey(0)
cv.destroyAllWindows()
```
![이동](https://user-images.githubusercontent.com/63354931/104878314-0ac09f00-599f-11eb-8e79-5a532cdf12e7.PNG)

### 4) 아핀변환
```
import numpy as np
import cv2 as cv

point_list = []

def mouse_callback(event, x, y, flags, param):

 #마우스 왼쪽 버튼 누를 때 마다 좌표를 리스트에 저장
    if event == cv.EVENT_LBUTTONDOWN: 

        print("(%d, %d)" % (x, y))

        point_list.append((x, y))
        cv.circle(img_color, (x, y), 3, (0, 0, 255), -1)

 
cv.namedWindow('source') #콜백 함수 등록
cv.setMouseCallback('source', mouse_callback)

img_color = cv.imread('view.jpg')

#마우스 클릭으로 세 점 지정
while(True): 

    cv.imshow('source', img_color)

    if cv.waitKey(1) == 32: #스페이스 바 누르면 루프에서 빠져나옴
        break


height, weight = img_color.shape[:2]

#오른쪽 상단의 대응점만 Y좌표가 아래로 100만큼 이동하도록.
pts1 = np.float32([point_list[0], point_list[1], point_list[2]])
pts2 = np.float32([point_list[0], point_list[1], point_list[2]])
pts2[1][1] += 100


M = cv.getAffineTransform(pts1,pts2) #아핀 변환 행렬 생성


img_result = cv.warpAffine(img_color, M, (weight,height))

 #결과
cv.imshow("result", img_result)
cv.waitKey(0)
cv.destroyAllWindows()
```
![](https://github.com/rebreather/opencvstudy-1/blob/main/Images/%EC%9D%B4%EB%AF%B8%EC%A7%80%20%EC%95%84%ED%95%80%EB%B3%80%ED%99%98.PNG)