## 외부 LED 점멸
## ESP32S2 보드 구조
![KakaoTalk_20230415_135917538](https://user-images.githubusercontent.com/127476731/232184113-0f7a4d87-f2c2-45ab-9fc5-e2f83a4fc8f2.jpg)


## 1. 아래 사진과 같이 연결한다.

![실습2 사진](https://user-images.githubusercontent.com/127476731/232183104-e7498ab8-2317-4eff-bb44-bbe62da5d8ce.jpg)

## 2. 아래 실습 코드 입력 후 업로드
const int ledPin = 22;

void setup() {           
pinMode(ledPin, OUTPUT);          
}

void loop() {       
digitalWrite(ledPin, HIGH);    
delay(1000);    
digitalWrite(ledPin, LOW);       
delay(1000);          
}
![실습2](https://user-images.githubusercontent.com/127476731/232183524-5fb29566-6f28-4588-8c35-56adddedfbd1.png)

## 외부 LED 점멸 실습 완료 영상

https://user-images.githubusercontent.com/127476731/232183689-f1653543-658c-46c0-a44d-d11f2cd8ecba.mp4





