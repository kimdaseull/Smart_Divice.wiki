## 1.아두이노 IDE 설치 (아래 링크)

https://www.arduino.cc/en/software

## 2. ESP32 연결
파일 > 환경설정 > Additional boards managers URLs 에 아래 URL 붙여 넣기

 (https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_dev_index.json)

## 3. esp32 설치 -> esp32 연결
(툴>보드>ESP32>해당 ESP32 종류 확인 후 설정)

## 4.실습 코드 입력 후 업로드

const int ledPin = 2; 

void setup() {
  pinMode(ledPin, OUTPUT);  
}

void loop() {
  digitalWrite(ledPin, HIGH);  
  delay(1000);                 
  digitalWrite(ledPin, LOW);  
  delay(1000);           
}

![224250150-c8369058-7dd8-46db-a517-3809cc3ae184](https://user-images.githubusercontent.com/127476731/231951722-06872373-43d2-43ba-9278-15cefb33dbea.png)

## LED 점등 실습 완료 영상
https://user-images.githubusercontent.com/127476731/231951750-2de6590e-09ec-4018-ac24-78c9700aeaca.mp4











