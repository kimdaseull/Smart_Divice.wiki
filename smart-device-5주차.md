## 온습도 센서 및 LCD
## (실습 1) DHT11 출력
### 1. 아래의 라이브러리 설치
라이브러리->DHT 검색-> 설치

![실습4-1](https://user-images.githubusercontent.com/127476731/232189144-c8301538-cf6a-4e8a-8735-002aaa72b6a5.png)

### 2. 아래 사진과 같이 연결

![실습4-3](https://user-images.githubusercontent.com/127476731/232189461-5d76fcd3-e4eb-4258-aa5e-ed5c0edca188.jpg)

### 3. 아래 실습 코드 입력 후 업로드
#include "DHT.h"        
#define DHTPIN 13          
#define DHTTYPE DHT11         
DHT dht (DHTPIN, DHTTYPE);                     

void setup() {              
Serial.begin (9600);             
dht.begin();             
}                      
  
void loop() {            
Serial.print (F("Hum: ")) ;               
Serial.print(dht.readHumidity());            
Serial.print (F(" % "));             
Serial.print(F("Temp: "));                     
Serial.print(dht.readTemperature());                
Serial.println(F(" *C "));                     
delay (2000);                       
}         
                           
![실습4-7](https://user-images.githubusercontent.com/127476731/232190804-052628ab-1e0b-4a42-8bce-79a963ab9fca.png)

### 3. DHT Serial Moniter 확인
Tools -> Serial Moniter 들어간 후 확인
 
![실습4-4](https://user-images.githubusercontent.com/127476731/232190429-746d0a0b-608e-454f-b4b0-3dcc9e8fb4a2.jpg)

### 4. Serial Plotter 확인
1)) Hum
 1. 아래 코드로 변경 후 업로드               
void loop() {                      
Serial.print (F("Hum: ")) ;                     
Serial.print(dht.readHumidity());                  
Serial.print (F(" % "));                         
Serial.print(F("Temp: "));                   
Serial.print(dht.readTemperature());                    
Serial.println(F(" *C "));                          
delay (200);                       
Serial.println(dht.readHumidity());                    
}     

![KakaoTalk_20230415_160219549](https://user-images.githubusercontent.com/127476731/232194078-b8a317b8-9a8e-45c7-9236-32084366ebfe.png)
                   
2. Tools -> Serial Plotter 들어간 후 확인

2)) Tem
 1. 아래 코드로 변경 후 업로드           
void loop() {                    
Serial.print (F("Hum: ")) ;           
Serial.print(dht.readHumidity());                
Serial.print (F(" % "));               
Serial.print(F("Temp: "));              
Serial.print(dht.readTemperature());              
Serial.println(F(" *C "));                      
delay (200);                   
Serial.println(dht.readTemperature());                   
}        

![KakaoTalk_20230415_155117249](https://user-images.githubusercontent.com/127476731/232193983-4cd3f79d-f595-46c3-b25e-f4b73c8db2c0.png)

2. Tools -> Serial Plotter 들어간 후 확인

https://user-images.githubusercontent.com/127476731/232194018-ebf2fb1e-4b20-4a2c-b09d-66009667177c.mp4

## (실습 2)LCD "hello, word!" 출력
### 1. 아래의 라이브러리 설치
라이브러리-> LiquidCrystal 검색-> 설치

![image](https://user-images.githubusercontent.com/127476731/232264397-754a92c1-6ea8-4e49-a551-73c5f1e55b49.png)

### 2. 아래 사진과 같이 연결

 ![KakaoTalk_20230416_121758363](https://user-images.githubusercontent.com/127476731/232264497-17166e4f-2b64-403e-be96-e71a04c5800f.jpg)

### 3. 아래 실습 코드 입력 후 업로드
#include <LiquidCrystal_I2C.h>
int lcdColumns=16;
int lcdRows=2;
LiquidCrystal_I2C lcd (0X27,lcdColumns,lcdRows);

void setup(){
lcd.init();
lcd.backlight();
}

void loop(){
lcd.setCursor(0,0);
lcd.print("hellow,world!");
delay(1000);
lcd.clear();
lcd.setCursor(0,1);
lcd.print("hellow,world!");
delay(1000);
lcd.clear();
}

![실습4-2](https://user-images.githubusercontent.com/127476731/232264627-3370ac87-3c0c-48b7-bb45-ab1590b4a1d2.png)

### LCD "hello, word!" 출력 실습 완료 영상

![실습4-6](https://user-images.githubusercontent.com/127476731/232264696-51f74700-cb23-4148-91c3-b7f71fd9bd9d.jpg)



