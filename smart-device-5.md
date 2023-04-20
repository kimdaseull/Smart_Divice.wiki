# 블루투스 ESP32 LED 점멸
## 1. 아래 사진과 같이 연결

![KakaoTalk_20230420_222915282](https://user-images.githubusercontent.com/127476731/233383793-6e3d1bce-de63-457b-8d88-aa7068f8f04e.jpg)

## 2. 아래 실습 코드 입력 후 업로드
#include "BluetoothSerial.h"                                      
#if !defined(CONFIG_BT_ENABLED) || !defined(CONFIG_BLUEDROID_ENABLED)         
#error Bluetooth is not enabled! Please run `make menuconfig` to and enable it         
#endif                                          
BluetoothSerial SerialBT;                                    
#define LED2 22                                            
void setup() {                                     
  Serial.begin(115200);                                
  SerialBT.begin("device");                                  
  Serial.println("The device started, now you can pair it with bluetooth!");     
  pinMode(LED2, OUTPUT);                                     
}                                       
void loop() {                                 
  if (Serial.available()) {                    
    SerialBT.write(Serial.read());               
  }                                    
  if (SerialBT.available()) {                
    char txt = SerialBT.read();                  
    Serial.write(txt);                          
    if(txt == 'o'){                                
      digitalWrite(LED2, HIGH);                 
    } else if(txt == 'x'){                          
      digitalWrite(LED2, LOW);                    
    }                         
  }                            
  delay(20);                                          
}  
     
![d](https://user-images.githubusercontent.com/127476731/233384600-d341f1df-052f-41e6-a05b-717832579ae6.png)

## 3. 스마트폰에 Serial Bluetooth Terminal 설치

## 4. ESP32 연결
스마트폰: 블루투스 -> ESP32 연결                                   
Serial Bluetooth Terminal -> Devices -> ESP32 (device) 연결

## 5. 실습
 -'O' 입력 -> 불이 들어온다

![KakaoTalk_20230420_222914819](https://user-images.githubusercontent.com/127476731/233386742-7e35397e-3fbd-4a3b-acb3-7b8d56e0136d.jpg)

-'X' 입력 -> 불이 꺼진다

![KakaoTalk_20230420_222914273](https://user-images.githubusercontent.com/127476731/233386762-8c7e4b53-8090-4e60-825b-7569be37ea4b.jpg)
