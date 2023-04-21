## 외부 LED 2개 점멸
## 1. 아래 사진과 같이 연결

![실습3-1](https://user-images.githubusercontent.com/127476731/232186358-79fe92fa-a1ee-4a9f-a833-994ecaa3685f.jpg)

## 아래 실습 코드 입력 후 업로드
int ledPin_1 = 23;       
int ledPin_2 = 22;      

void setup() {               
pinMode(ledPin_1, OUTPUT);         
pinMode(ledPin_2, OUTPUT);        
}           
 
void loop() {            
digitalWrite(ledPin_1, HIGH);             
digitalWrite(ledPin_2, HIGH);          
delay(1000);          
digitalWrite(ledPin_1, LOW);          
digitalWrite(ledPin_2, LOW);          
delay(1000);                     
}

![실습3](https://user-images.githubusercontent.com/127476731/232186922-db2e993a-7395-48c3-aac2-08941bc906fa.png)

## 외부 LED 2개 점멸 실습 완료 영상

https://user-images.githubusercontent.com/127476731/232186963-0fb15220-3aa2-45b4-b100-656902aec8dd.mp4





