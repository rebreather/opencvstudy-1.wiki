
##### [참고 사이트 : https://diyver.tistory.com/50](https://diyver.tistory.com/50)

### 1. c++ opencv 라이브러리 설치방법
[VisualStuio 2019 설치방법](https://diyver.tistory.com/49)
1. [OpenCV](https://opencv.org/releases/)를 다운 받아줍니다.
2. VisuialStuio에서 C++ 로 프로젝트를 만들어 줍니다.
3. 위치한 프로젝트를 클릭하여 OpenCV속성을 열어줍니다.<img width="500" src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2F6jGKc%2FbtqERQksCnq%2FXW7KQl08b4Qgl1L4GmLpf0%2Fimg.png">
4. 속성페이지가 뜨면 구성은 모든구성으로 플랫폼은 x64로 설정해줍니다. <img width="500" src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FcDO9VD%2FbtqEP2GqeD4%2FzSsXTWb1qoqsJqkvBKYDw1%2Fimg.png">
5. C/C++ 탭의 일반선택후 추가 포함 디렉터리에 OpenCV를 설치한 경로를 입력합니다. <img width="500" src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2Fuuhqy%2FbtqESVSFFud%2FnW9dslh9itaVRlFpmYhED0%2Fimg.png">
6. 링커탭에서 일반을 클릭한다음 추가 라이브러리 디렉터리에다가 OpenCV설치한 경로의 \build\x64\vc15\lib 주소를 입력해줍니다. 
<img width="500" src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FcBW3Gw%2FbtqEQtjsePD%2FspP0zZK7dX7hAX98pEP9W1%2Fimg.png">

7. 링커탭의 입력을 선택한다음 추가 종속성 앞부분에다가 opencv_world---d.lib; 을 넣어줍니다. 자신의 버전에 따른 파일명을 확인 하는 방법은 Opencv 설치폴더\bulid\x64\vc15\lib 에 들어간다음 opencv_wordl---d.lib 파일을 확인 할수있습니다. <img width="500" src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FbLLags%2FbtqESXwgkvg%2FhNshHoMRYobTmZKpm978VK%2Fimg.png">
8. VisuialStuio 상단부분에 Debug와 x64로 설정 되어 있는지 확인을 합니다. <img idth="500" src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FdOD0Yy%2FbtqESH8gIcL%2Fecw9ZLAdWpJU5u111RJqYK%2Fimg.png">
9. Opencv 설치폴더\build\x64\vc15\bin 폴더에 들어가서 opencv_world--.dll , opencv_world---d.dll 파일을 복사해줍니다. <img width="500" src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FUCAbe%2FbtqESW5boqG%2FFO8h22itUM4rPKE3BFaVL0%2Fimg.png">
10. 복사한 파일을 프로젝트 저장위치에다가 붙여줍니다. 저장위치는 모른다면 솔루션 탐색기를 우클린한다음 파일 탐색기에서 폴더열기를 눌러주면 폴더가 열립니다. 

<img width="500" src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2Fbtll9h%2FbtqEQXLp29M%2FCGEEJtm66V0dY0f5ISp010%2Fimg.png"> <img width="500" src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FdnAAqQ%2FbtqEQs51nx0%2FkWsyxhVZ1r9S9ma3euakY0%2Fimg.png">

[참고 사이트](https://diyver.tistory.com/50):https://diyver.tistory.com/50
### 2. c++ opencv 이미지 오픈 방법
1. 자신이 사용할 이미지를 자신이 만든 프로젝트의 폴더에 넣어 줍니다.
2. 이미지 불러오는 코드
```
#include <opencv2/imgcodecs.hpp>
#include <opencv2/video.hpp>
#include <opencv2/highgui.hpp>

#include <iostream>
#include <stdio.h>

using namespace cv;
using namespace std;

int main(int ac, char** av)
{
	Mat img = imread("opencv.png");//자신이 저장한 이미지 이름을 넣어줍니다.
        // 이미지를 넣어줄때 상대경로라면 실행 파일 위치에 넣어줘야 합니다.
        // 실행파일위치가 아니라면 절대 경로로 표시를 해줘야 합니다.
	imshow("img", img);//이미지를 출력 시킵니다.
	waitKey(0); // 0을 입력할때까지 기달립니다.

	return 0;
}
```

### 3. 출력 화면
![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FcOSQWj%2FbtqRQTvMVl3%2Fu9nrcmzkOiceP9O8MQHp3K%2Fimg.png)
