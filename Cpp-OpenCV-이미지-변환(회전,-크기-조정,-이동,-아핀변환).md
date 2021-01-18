##### 참고 서적 : 알짜배기 예제로 배우는 OpenCV (이정주 지음)
### 1) 회전
getRotationMatrix2D 함수를 사용하여 회전 행렬을 생성하고 warpAffine함수를 사용하여 이미지에 회전 변환을 적용한다.
```
#include<opencv2/opencv.hpp>

using namespace cv;

int main()
{
	Mat img_color;
	img_color = imread("test.jpg", IMREAD_COLOR);
	imshow("color", img_color);

	int height = img_color.rows; //행
	int width = img_color.cols; //렬

	//이미지 중앙을 중심으로 반시계 방향으로 45도 회전하는 행렬을 생성.
	Mat M = getRotationMatrix2D(Point(width / 2.0, height / 2.0), //회전 할 때 중심점
		90, // 회전 각도(양수는 반시계 방향, 음수는 시계 방향
		1); //이미지 배율. 1이면 원래 크기

	//회전 행렬 M을 이미지 img_color에 적용한다.
	Mat img_rotated;
	warpAffine(img_color, img_rotated, M, Size(width, height));
	imshow("rotation", img_rotated);
	waitKey(0);

	return 0;
}
```
<img width="500" src="https://github.com/rebreather/opencvstudy-1/blob/main/Images/%EC%9D%B4%EB%AF%B8%EC%A7%80%20%ED%9A%8C%EC%A0%84%20%EB%B3%80%ED%99%98-45%EB%8F%84.png">

### 2) 크기조정
이미지의 크기를 원래 크기보다 크게, 또는 작게 만드는 변환
```
#include <opencv2/opencv.hpp>

using namespace cv;

int main()
{
    Mat img_color;

    img_color = imread("cat.jpg"); //이미지 불러오기
    imshow("original", img_color);

    Mat img_result;

    //이미지 확대, 축소 비율을 적을 수 있다.
    //여기에선 가로방향(fx)으로 2배, 세로 방향(fy)으로 2배 확대함
    //이미지 확대시에는 보간법으로 INTER_CUBIC 또는 INTER_LINEAR를 권장함
    resize(img_color, img_result, Size(), 2, 2, INTER_CUBIC);
    imshow("x2 INTER_CUBIC", img_result);

    int width = img_color.cols;
    int height = img_color.rows;

    //확대 및 축소되는 이미지 크기를 너비와 높이로 지정할 수 있음. 여기선 3배 확대
    resize(img_color, img_result, Size(3 * width, 3 * height), INTER_LINEAR);
    imshow("x3 INTER_LINEAR", img_result);

    //이미지의 너비와 높이르 0.5배 줄임
    resize(img_color, img_result, Size(), 0.5, 0.5, INTER_AREA);
    imshow("x0.5 INTER_AREA", img_result);

    waitKey(0);

    return 0;

}
```
<img width="500" src="https://github.com/rebreather/opencvstudy-1/blob/main/Images/%EC%9D%B4%EB%AF%B8%EC%A7%80%20%ED%81%AC%EA%B8%B0%20%EB%B3%80%ED%99%98.png">

### 3)이동 
이미지의 모든 점을 같은 방향으로 같은 거리로 이동시키는 변환.
이동 행렬을 작성한 후, warpAffine함수를 사용하여 이미지에 적용함.
```
#include <opencv2/opencv.hpp>

using namespace cv;

int main()
{
    Mat img_color;
    img_color = imread("cat.jpg");
    imshow("original", img_color);


    int height = img_color.rows; //행
    int width = img_color.cols; //렬

    //이미지를 오른쪽으로 100, 아래로 50 이동시키는 이동행렬을 만듦.
    Mat M(2, 3, CV_64F, Scalar(0.0));

    M.at<double>(0, 0) = 1;
    M.at<double>(1, 1) = 1;
    M.at<double>(0, 2) = 100;
    M.at<double>(1, 2) = 50;

    //이동 행렬을 이미지에 적용함.
    Mat img_translation;
    warpAffine(img_color, img_translation, M, Size(width, height));

    imshow("translation", img_translation);
    waitKey(0);

}
```
<img width="500" src="https://github.com/rebreather/opencvstudy-1/blob/main/Images/%EC%9D%B4%EB%AF%B8%EC%A7%80%20%EC%9D%B4%EB%8F%99%20%EB%B3%80%ED%99%98.PNG">

### 4) 아핀변환
```
#include <opencv2/opencv.hpp>
#include <iostream>

using namespace cv;
using namespace std;

Point2f src[3];
int idx = 0;
Mat img_color;

void mouse_callback(int event, int x, int y, int flags, void* userdata)
{
	if (event == EVENT_LBUTTONDOWN) //마우스 왼쪽 버튼 누를 때마다 좌표를 리스트에 저장
	{
		src[idx] = Point2f(x, y);
		idx++;

		cout << "(" << x << ", " << y << ")" << endl;

		circle(img_color, Point(x, y), 3, Scalar(0, 0, 255), -1);
	}
}


int main()
{
	//마우스 콜백함수를 등록
	namedWindow("source");
	setMouseCallback("source", mouse_callback);

	img_color = imread("test.jpg"); //사용할 이미지 불러오기


	while (1) { //반복하면서 마우스 클릭으로 세 점을 지정하도록 함.

		imshow("source", img_color);

		if (waitKey(1) == 32) //스페이스바 누르면 루프에서 빠져나옴
			break;
	}


	int height = img_color.rows;
	int width = img_color.cols;

	//오른쪽 상단의 대응점만 Y좌표가 아래로 100 이동하도록 지정.
	Point2f dst[3];
	dst[0] = src[0];
	dst[1] = Point2f(src[1].x, src[1].y + 100);
	dst[2] = src[2];

	//아핀 변환 생성
	Mat M;
	M = getAffineTransform(src, dst);


	Mat img_result; //아핀변환 적용
	warpAffine(img_color, img_result, M, Size(width, height));


	//결과
	imshow("result", img_result);
	waitKey(0);

	return 0;
}
```
![](https://github.com/rebreather/opencvstudy-1/blob/main/Images/%EC%9D%B4%EB%AF%B8%EC%A7%80%20%EC%95%84%ED%95%80%EB%B3%80%ED%99%98.PNG)