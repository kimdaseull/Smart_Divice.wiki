# Node-Red 실습
## 1.Node-Red 설치
### 1. 아래 링크를 통하여 설치한다. (18.16.0)            
http://nodejs.org/en%EC%97%90%EC%84%9C

### 2. cmd에 순서대로 명령어를 입력를 입력한다.
1) npm install -g --unsafe-perm node-red
2) npm install -g --unsafe-perm node-red-admin
3) node-red (실행 확인 후 종료)

### 3. cmd에 아래의 명령어 입력한 후에 비밀번호 입력
node-red-admin hash-pw

### 4. 비밀번호 입력 후 나오는 Hash를 복사한다.

### 5.아래의 파일을 실행 후 주석제거
 C:\Users(사용자 이름).node-red\settings.js  <-파일 실행         
- adminAuth 부분을 주석 제거한다.

### 6. password에 있는 hash를 4번에서 복사한 것으로 바꾼다.

### 7. 다시 cmd를 실행 후 node-red를 입력 후 실행
- 위 사진과 같이 [info] Server now running at http://127과 같은 주소가 나오는데 이 주소를 실행한다.

### 8. admin,pw에 설정한 password를 넣어 실행

### 9. inject와 debug를 가져온 후 연결
- inject를 클릭하여 timestamp를 string으로 변경
- Hello World!를 입력한 뒤 우측 상단 배포 후 Helloworld 옆에 있는 버튼 debug에서 출력 되는지 확인




 