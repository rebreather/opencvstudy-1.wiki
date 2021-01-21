##### 참고 서적 : 알짜배기 예제로 배우는 OpenCV (이정주 지음)
### 라벨링이란
1) 이진화 영상으로 바꾼 후 각 흰색 영영을 구분하기 위해 영역마다 번호를 부여하는 것
2) OpenCV에서는 라벨링을 위해 connectedComponentsWithStats 함수를 사용
```
#include <opencv2/opencv.hpp>
#include <iostream>

using namespace cv;
using namespace std;

int main()
{
	Mat img_color = imread("label.jpg", 1);
	Mat img_gray;
	cvtColor(img_color, img_gray, COLOR_BGR2GRAY);
	imshow("result", img_gray);
	waitKey(0);

	// 엣지를 검출 검출된 엣지부분만 흰색
	Mat img_edge;
	Canny(img_gray,img_edge,50, 150);
	imshow("result", img_edge);
	waitKey(0);

	// 관심물체가 흰색이 되어야 하므로 반전
	bitwise_not(img_edge,img_edge);
	imshow("result", img_edge);
	waitKey(0);

	// 컨투어를 찾아서 외곽선을 보강
	vector<vector<Point>> contours;
	findContours(img_edge.clone(), contours, RETR_LIST, CHAIN_APPROX_SIMPLE);
	drawContours(img_edge, contours, -1, Scalar(0, 0, 0), 1);
	imshow("result", img_edge);
	waitKey(0);

	// 흰색 영역에 대해 라벨링
	Mat labels, stats, centroids;
	int nlabels = connectedComponentsWithStats(img_edge, labels, stats, centroids);

	for (int i = 0; i < nlabels; i++)
	{
		// 배경을 제외
		if (i < 2) continue;
		int area = stats.at<int>(i, CC_STAT_AREA);
		int center_x = centroids.at<double>(i, 0);
		int center_y = centroids.at<double>(i, 1);
		int left = stats.at<int>(i, CC_STAT_LEFT);
		int top = stats.at<int>(i, CC_STAT_TOP);
		int width = stats.at<int>(i, CC_STAT_WIDTH);
		int height = stats.at<int>(i, CC_STAT_HEIGHT);

		if (area > 50)
		{
			// 영역 외곽에 사각형을 그립니다.
			rectangle(img_color, Point(left, top), Point(left + width, top + height), Scalar(0, 0, 255), 1);
			// 영역의 중심에 원을 그립니다.
			circle(img_color, Point(center_x, center_y), 5, (255, 0, 0), 1);
			// 라벨 번호 표시
			putText(img_color, std::to_string(i), Point(left + 20, top + 20), FONT_HERSHEY_SIMPLEX, 1, Scalar(255, 0, 0), 2);
		}
	}

	// 결과창
	imshow("result", img_color);
	waitKey(0);
}
```
<img width="500" src="https://github.com/Agratos/opencv-study-group1/blob/main/Images/labeling.PNG">

### 3) 키보드 라벨링
![키보드 라벨링 1](https://github.com/rebreather/opencvstudy-1/blob/main/Images/%ED%82%A4%EB%B3%B4%EB%93%9C%20%EB%9D%BC%EB%B2%A8%EB%A7%811.png)
![키보드 라벨링2](https://github.com/rebreather/opencvstudy-1/blob/main/Images/%ED%82%A4%EB%B3%B4%EB%93%9C%20%EB%9D%BC%EB%B2%A8%EB%A7%812.PNG)
![키보드3 원본 ](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FbSNthf%2FbtqUczu8Inr%2F5UID1Zg5pVaV8ntDULg6YK%2Fimg.png)
![키보드 라벨링3](https://github.com/rebreather/opencvstudy-1/blob/main/Images/%ED%82%A4%EB%B3%B4%EB%93%9C%20%EB%9D%BC%EB%B2%A8%EB%A7%813.PNG)



### 4) 키보드 이미지 도형인식
이미지를 불러와 그레이 스케일로 변환 후, 이진화하여 바이너리 이미지로 변환한다. 바이너리 이미지로부터 컨투어를 검출하여 도형을 구성하는 컨투어를 직선으로 근사화 시킨 후, 근사화된 엣지의 개수로 어떤 도형인지 인식하여 컨투어 내부에 해당 도형을 적어준다.
```
#include <opencv2/opencv.hpp>
#include <iostream>  
#include <string> 

using namespace cv;
using namespace std;

//Contour 영역 내에 텍스트를 쓰기 위해 사용함
void setLabel(Mat& image, string str, vector<Point> contour)
{
    int fontface = FONT_HERSHEY_SIMPLEX;
    double scale = 0.5;
    int thickness = 1;
    int baseline = 0;

    Size text = getTextSize(str, fontface, scale, thickness, &baseline);
    Rect r = boundingRect(contour);

    Point pt(r.x + ((r.width - text.width) / 2), 
        r.y + ((r.height + text.height) / 2));

    rectangle(image, pt + Point(0, baseline), pt + Point(text.width,
        -text.height), CV_RGB(200, 200, 200), FILLED);
    putText(image, str, pt, fontface, scale, CV_RGB(0, 0, 0), thickness, 8);
}



int main(int, char**)
{
    Mat img_color, img_result, img_gray;
 
    //이미지를 불러와 그레이 스케일로 변환
    img_color = imread("test.jpeg", IMREAD_COLOR);
    cvtColor(img_color, img_gray, COLOR_BGR2GRAY);

    //바이너리 이미지로 변환
    Mat binary_image;
    threshold(img_gray, img_gray, 30, 255, THRESH_BINARY_INV | THRESH_OTSU);

    //컨투어를 찾기
    vector<vector<Point> > contours;
    findContours(img_gray, contours, RETR_EXTERNAL, CHAIN_APPROX_SIMPLE);


    vector<Point2f> approx;
    img_result = img_color.clone();

    for (size_t i = 0; i < contours.size(); i++)
    { 
        //contour를 근사화
        approxPolyDP(Mat(contours[i]), approx, 
            arcLength(Mat(contours[i]), true)*0.005, true);

        //도형 외곽에 컨투어 그려주기
        int size = approx.size();
        line(img_result, approx[0], approx[approx.size() - 1], 
            Scalar(0, 255, 0), 3);

        for (int k = 0; k < size - 1; k++)
            line(img_result, approx[k], approx[k + 1], 
                Scalar(0, 255, 0), 3);

        //도형을 판정하여 라벨을 컨투어 영역에 적어줌
        if (isContourConvex(Mat(approx)))
        {
            if (size == 3)
                setLabel(img_result, "triangle", contours[i]); 

            else if (size == 4) 
                setLabel(img_result, "rectangle", contours[i]); 

            else if (size == 5) 
                setLabel(img_result, "pentagon", contours[i]); 

            else if (size == 6) 
                setLabel(img_result, "hexagon", contours[i]);  

            else if (size == 10) 
                setLabel(img_result, "decagon", contours[i]);    
            else 
                setLabel(img_result, to_string(approx.size()), contours[i]);
        }

        //위 조건에 해당 안되는 경우는 찾아낸 꼭지점 개수를 표시
        else setLabel(img_result, to_string(approx.size()), contours[i]);
        

    }

    imshow("original", img_color);
    imshow("result", img_result);


    waitKey(0);


    return 0;
}
```
![키보드 도형인식](https://github.com/rebreather/opencvstudy-1/blob/main/Images/%ED%82%A4%EB%B3%B4%EB%93%9C%20%EB%8F%84%ED%98%95%EC%9D%B8%EC%8B%9D%20cpp.PNG)

Epilson 값을 높였을 때
##### Epilson : 근사 정확도, 오차 범위
![오차 범위 높였을 때 ](https://github.com/rebreather/opencvstudy-1/blob/main/Images/%EB%8F%84%ED%98%95%EC%9D%B8%EC%8B%9D%20cpp%20%EA%B7%BC%EC%82%BF%EA%B0%92%20%EC%A0%95%ED%99%95%EB%8F%84%20%EB%82%AE%EC%B6%A4.PNG)
