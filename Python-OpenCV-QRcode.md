### 1) 캠을 이용해 QR code 인식하기
먼저 cmd 창을 켜 pip install pyzbar 명령어를 입력해 pyzbar을 설치한다.
pyzbar : zbar 라이브러리를 이용하여 파이썬에서 큐알코드를 읽는다.
참조 사이트 : https://github.com/kairess/qrcode_barcode_detection/blob/master/video.py

```
import pyzbar.pyzbar as pyzbar
import cv2

cap = cv2.VideoCapture(0)

i = 0
while(cap.isOpened()):
  ret, img = cap.read() #계속 캡쳐 시작

  if not ret:
    continue

  gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)
     
  decoded = pyzbar.decode(gray)

  for d in decoded: 
    x, y, w, h = d.rect

    barcode_data = d.data.decode("utf-8")
    barcode_type = d.type

    cv2.rectangle(img, (x, y), (x + w, y + h), (0, 0, 255), 2)

    text = '%s (%s)' % (barcode_data, barcode_type)
    cv2.putText(img, text, (x, y), cv2.FONT_HERSHEY_SIMPLEX, 1, (0, 255, 255), 2, cv2.LINE_AA)

  cv2.imshow('img', img)

  key = cv2.waitKey(1)
  if key == ord('q'): #q키를 누르면 이미지 창이 꺼진다
    break
  elif key == ord('s'): #s키를 누르면 캡쳐된다.
    i += 1
    cv2.imwrite('c_%03d.jpg' % i, img)

cap.release()
cv2.destroyAllWindows()
```
![파이썬 큐알코드 인식](https://github.com/rebreather/opencvstudy-1/blob/main/Images/%ED%8C%8C%EC%9D%B4%EC%8D%AC%20%ED%81%90%EC%95%8C%EC%BD%94%EB%93%9C%20%EC%9D%B8%EC%8B%9D.png)
![파이썬 큐알코드 인식 터미널 창 ](https://github.com/rebreather/opencvstudy-1/blob/main/Images/%ED%8C%8C%EC%9D%B4%EC%8D%AC%20%ED%81%90%EC%95%8C%EC%BD%94%EB%93%9C%20%EC%9D%B8%EC%8B%9D%20-%20%ED%84%B0%EB%AF%B8%EB%84%90%EC%B0%BD.PNG)