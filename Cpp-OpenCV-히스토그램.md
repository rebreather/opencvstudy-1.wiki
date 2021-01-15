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
void cv::calcHist(const Mat* images, int nimages, cont inst* channels, InputArray Mask, OuptArray hist, int dims, const int* histSize, const float** ranges, bool uniform=true, bool accumulate=fasle)
1. images : uint8 or float32 타입 사용
2. channels : 히스토그램을 계산할 채널의 인덱스(컬러:3, 흑백:1)
3. mask : 마스크 이미지, 전체 이미지에 대한 히스토그램을 구할 거라면 None or Mat()사용, 일부분에 대한 히스토그램을 구하려고 한다면 마스크 이미지를 생성하여 제공 해야 합니다.
4. histSize : 계산할 히스토그램 막대(BIN)의 개수
5. ranges : 히스토그램을 계산할 범위

### 흑백 히스토그램
```
int main(int ac, char** av) {

	Mat img_1 = imread("test.jpg", 0);	//이미지를 grayscale로 불러옴

	Mat img_2 = img_1 * 2;
	Mat img_3 = img_1 / 2;
	Mat img_hist;

	MatND histogram;

	const int* channel_numbers = { 0 };
	float channel_range[] = { 0.0, 255.0 };
	const float* channel_ranges = channel_range;
	int number_bins = 255;

	calcHist(&img_1, 1, channel_numbers, Mat(), histogram, 1, &number_bins, &channel_ranges);

	// plot the histogram
	int hist_w = img_1.cols;
	int hist_h = img_1.rows;
	int bin_w = cvRound((double)hist_w / number_bins);

	Mat hist_img(hist_h, hist_w, CV_8UC1, Scalar::all(0));
	normalize(histogram, histogram, 0, hist_img.rows, NORM_MINMAX, -1, Mat());

	for (int i = 1; i < number_bins; i++)
	{
		line(hist_img, Point(bin_w * (i - 1), hist_h - cvRound(histogram.at<float>(i - 1))), Point(bin_w * (i), hist_h - cvRound(histogram.at<float>(i))), Scalar(255, 0, 0), 1, 8, 0);
	}

	imshow("Origianl", img_1);
	imshow("Histogram", hist_img);

	//imshow("original", img_1);
	imshow("img_mul", img_2);
	//imshow("img_div", img_3);

	waitKey(0);

	return 0;
}
```
<img width="500" height="500" src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2Fb1HDbs%2FbtqvlTp2dNf%2FncQ4cEQchBimVSvNLKpXX0%2Fimg.png">

### 히스토그램 평활화
1. 밝기를 비슷하게 만들어준다
2. 빛의 밝기를 조절 (밝음->어둡게, 어두움->밝게)
3. OpenCV에서 제공하는 equalizeHist(input,output) 사용
```
int main(int ac, char** av) {

	Mat img_1 = imread("test.jpg", 0);	//이미지를 grayscale로 불러옴

	Mat hist_img;

	equalizeHist(img_1, hist_img);

	imshow("Original", img_1);
	imshow("Histogram equalization", hist_img);

	waitKey(0);

	return 0;
}
```
<img width="500" src="https://t1.daumcdn.net/cfile/tistory/245CB33B54291BFC1C">