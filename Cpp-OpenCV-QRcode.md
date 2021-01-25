### 1) 왜곡된 QR코드 이미지 인식하기
참조 사이트 : https://learnopencv.com/opencv-qr-code-scanner-c-and-python/
```
#include <opencv2/objdetect.hpp>
#include <opencv2/imgcodecs.hpp>
#include <opencv2/highgui/highgui.hpp>
#include <opencv2/imgproc/imgproc.hpp>
#include <iostream>

using namespace cv;
using namespace std;


void display(Mat& im, Mat& bbox)
{
    int n = bbox.rows;
    for (int i = 0; i < n; i++)
    {
        line(im, Point2i(bbox.at<float>(i, 0), bbox.at<float>(i, 1)), Point2i(bbox.at<float>((i + 1) % n, 0), bbox.at<float>((i + 1) % n, 1)), Scalar(255, 0, 0), 3);
    }
    imshow("Result", im);
}

int main(int argc, char* argv[])
{
    // Read image
    Mat inputImage;
    if (argc > 1)
        inputImage = imread(argv[1]);
    else
        inputImage = imread("qr5.jpg");

    QRCodeDetector qrDecoder = QRCodeDetector::QRCodeDetector();

    Mat bbox, rectifiedImage;

    std::string data = qrDecoder.detectAndDecode(inputImage, bbox, rectifiedImage);
    if (data.length() > 0)
    {
        cout << "Decoded Data : " << data << endl;

        display(inputImage, bbox);
        rectifiedImage.convertTo(rectifiedImage, CV_8UC3);
        imshow("Rectified QRCode", rectifiedImage);

        waitKey(0);
    }
    else
        cout << "QR Code not detected" << endl;
}
```
![cpp 큐알코드 인식](https://github.com/rebreather/opencvstudy-1/blob/main/Images/cpp%20%ED%81%90%EC%95%8C%EC%BD%94%EB%93%9C%20%EC%9D%B8%EC%8B%9D.PNG )
![cpp 큐알코드 인식2](https://github.com/rebreather/opencvstudy-1/blob/main/Images/cpp%20%ED%81%90%EC%95%8C%EC%BD%94%EB%93%9C%20%EC%9D%B8%EC%8B%9D2.PNG)

### 2)인식 실패
![거꾸로 된 큐알코드](https://github.com/rebreather/opencvstudy-1/blob/main/QR%20code/qr1.jpg)
![인식 실패](https://github.com/rebreather/opencvstudy-1/blob/main/Images/cpp%20%ED%81%90%EC%95%8C%EC%BD%94%EB%93%9C%20%EC%9D%B8%EC%8B%9D%20%EC%8B%A4%ED%8C%A8.PNG)
