스마트 디바이스 수업 9주차
========================
* 목차
  * [MQTT란?](#mqtt란)
    * [MQTT](#mqtt)
    * [작동원리](#작동원리)
    * [브로커](#브로커)
  * [실습](#실습)
    * [초음파 모듈을 이용한 거리 측정](#초음파-모듈을-이용한-거리-측정)
    * [초음파 센서값 Publishing 하기](#초음파-센서값-publishing-하기)
  * [느낀점](#느낀점)
-------------------------
## *MQTT란?*
> ### **MQTT**
>> MQTT(Messege Queing Telemetry Transport)란 TCP/IP 위에서 작동하며, 클라이언트와 서버(브로커) 사이에 통신을 위해 사용되는 기술이다.   
> ### **작동원리**
>> ![image](https://github.com/KimIl0207/SmartDevice/assets/163235003/e5e70b3a-f1e1-4a99-ac3d-2f5ec6fb5c1a)   
>> MQTT에서 중요한 두 가지가 있는데, 바로 '토픽'과 '구독'이다. 클라이언트는 토픽을 구독하는 형식으로 브로커와 메세지를 주고받는다. 예를들어 "user1/esp32/buzzer" ( '/'를 통해 계층 구분이 용이하다) 라는 이름의 토픽을 설정하여 브로커에게 넘겨준 후 클라이언트가 해당 토픽을 구독하면 서로 실시간으로 메세지를 주고받음으로서 통신하는 형식이다. 다음으로는 브로커에 대해 알아보자.
> ### **브로커**
>> 브로커는 클라이언트 간 메시지를 중계하는 중심 서버의 역할을 한다. 브로커가 수행하는 기능들로는,   
>> * 메시지 라우팅 : 클라이언트가 발행한 메시지를 해당 토픽을 구독하고 있는 다른 클라이언트에게 전달해줌.
>> * 연결 관리 : 클라이언트의 연결 상태를 관리하고, 연결이 끊어졌을 때 이를 처리함.   
>> * QoS(Quality of Service) 관리 : 3가지 수준의 QoS 수준을 제공하여 메시지 전달의 신뢰성을 보장.
>>   * QoS 0 : "최소 한 번 전달 시도" - 메시지가 전달되지 않거나 여러 번 전달될 수 있음.
>>   * QoS 1 : "최소 한 번 전달 보장" - 메시지가 최소 한 번 전달되지만 중복될 수 있음.
>>   * QoS 2 : "정확히 한 번 전달" - 메시지가 정확히 한 번만 전달되도록 보장함.   
>> * 유지 관리 메시지 처리 : 클라이언트의 상태를 확인하고, 연결된 클라이언트에게 상태 정보를 주기적으로 전송함.
>> * 보안 관리 : MQTT 브로커는 인증, 권한 부여, 암호화를 통해 안전한 통신을 지원함.   
>> 
>> 정도가 있다고 볼 수 있겠다.   
## *실습*
> ### **초음파 모듈을 이용한 거리 측정**
>> 오늘의 실습은 초음파 모듈과 함께한다. 초음파 모듈의 센서를 통해 거리를 측정하는 실습이다. 소스 코드부터 보자.
>> ```C++
> > const int trigPin = 12;  // 초음파 센서의 트리거 핀
> > const int echoPin = 14;  // 초음파 센서의 에코 핀
>>
> > long duration;          // 음파의 왕복 시간(마이크로초)
> > float distanceCm;       // 거리(cm)
> > float distanceInch;     // 거리(인치)
>>
> > void setup() {
> >   Serial.begin(115200); // 시리얼 통신 시작 (통신 속도: 115200bps)
> >   pinMode(trigPin, OUTPUT);  // 트리거 핀을 출력으로 설정
> >   pinMode(echoPin, INPUT);   // 에코 핀을 입력으로 설정
> > }
>>
> > void loop() {
> >   digitalWrite(trigPin, LOW);           // 트리거 핀 LOW로 초기화
> >   delayMicroseconds(2);                 // 2 마이크로초 대기
> >   digitalWrite(trigPin, HIGH);          // 트리거 핀 HIGH로 설정하여 초음파 송신
> >   delayMicroseconds(10);                // 10 마이크로초 동안 
> >   digitalWrite(trigPin, LOW);           // 초음파 송신 종료
> >   
> >   duration = pulseIn(echoPin, HIGH);     // 에코 핀에서 초음파의 왕복 시간 측정
> >   
> >   distanceCm = duration * 0.034/2; // 거리 계산
> >   
> >   distanceInch = distanceCm * 0.393701; // 인치로 변환
> >   
> >   Serial.print("Distance: ");
> >   Serial.print(distanceCm);              // 거리 (cm)
> >   Serial.print("(cm)  ");
> >   Serial.print(distanceInch);            // 거리 (인치)
> >   Serial.println("(inch)");
> >   
> >   delay(1000);                           // 1초 대기
> > }
>> ```   
>> (위에 0.034라는 상수는 음속과 관련이 있다.)   
>> 모듈 연결은 다음과 같이 해주도록 하자.   
>> ![image](https://github.com/KimIl0207/SmartDevice/assets/163235003/6b5bc901-6c72-4f56-9408-8f5784166963)   
>> 실행 결과는 다음과 같다.   

https://github.com/KimIl0207/SmartDevice/assets/163235003/ea17919d-3df4-4bb8-9689-620916de63cb

>> 센서의 거리에 따라서 측정값이 커졌다 작아졌다 함을 볼 수 있다.   
> ### **초음파 센서값 Publishing 하기**
>> 이번에는 센서값을 Publishing해서 MQTT 앱으로 볼 수 있게 해보자. 필요한 라이브러리는 "PubSubClient(by Nick O'Leary)"이다. 미리 설치해두자. 소스코드를 보자.   
>> ```C++
> > #include <WiFi.h>          //Wi-Fi 연결 관련 라이브러리
> > #include <PubSubClient.h>  //MQTT 프로토콜을 사용하기 위한 라이브러리
>>
> > // 다음 변수들을 당신의 SSID와 비밀번호로 대체하세요.
> > const char* ssid = "Your_SSID";          // 사용하는 WiFi 네트워크 이름 (SSID)
> > const char* password = "Your_Password";  // 사용하는 WiFi 네트워크 비밀번호
>>
> > const int trigPin = 12;  // 초음파 센서의 트리거 핀
> > const int echoPin = 14;  // 초음파 센서의 에코 핀
>>
> > // MQTT 브로커 IP 주소를 여기에 입력하세요 (예: "192.168.1.144")
> > const char* mqtt_server = "test.mosquitto.org";
> > const int mqttPort = 1883;
>>
> > WiFiClient espClient;
> > PubSubClient client(espClient);
>>
> > long lastMsgTime = 0;
>>
> > void setup() {
> >   Serial.begin(115200);
> >   setup_wifi();
> >   client.setServer(mqtt_server, mqttPort);
>>
> >   pinMode(echoPin, INPUT);  // 에코 핀을 입력으로 설정
> >   // 트리거 핀 초기화
> >   pinMode(trigPin, OUTPUT);
> >   digitalWrite(trigPin, LOW);
> >   delayMicroseconds(2);
> > }
>>
> > void setup_wifi() {
> >   delay(10);
> >   // Wi-Fi 네트워크에 연결 시작
> >   Serial.println();
> >   Serial.print("연결 중인 Wi-Fi: ");
> >   Serial.println(ssid);
>>
> >   WiFi.begin(ssid, password);
>>
> >   while (WiFi.status() != WL_CONNECTED) {
> >     delay(500);
> >     Serial.print(".");
> >   }
>>
> >   Serial.println("");
> >   Serial.println("Wi-Fi 연결됨");
> >   Serial.println("IP 주소: ");
> >   Serial.println(WiFi.localIP());
> > }
>>
> > void reconnect() {
> >   // 연결이 될 때까지 반복
> >   while (!client.connected()) {
> >     Serial.print("MQTT 연결 시도 중...");
> >     // 랜덤 클라이언트 ID 생성
> >     String clientId = "ESP32Client-";
> >     clientId += String(random(0xffff), HEX);
> >     Serial.print("클라이언트 ID: ");
> >     Serial.println(clientId);
> >     // 연결 시도
> >     if (client.connect(clientId.c_str())) {
> >       Serial.println("연결됨");
> >     } else {
> >       Serial.print("실패, rc=");
> >       Serial.print(client.state());
> >       Serial.println(" 5초 후 다시 시도");
> >       // 5초 대기 후 다시 시도
> >       delay(5000);
> >     }
> >   }
> > }
>>
> > void loop() {
> >   if (!client.connected()) {
> >     reconnect();
> >   }
> >   // 클라이언트가 메시지를 처리하고 서버와 연결 유지
> >   client.loop();
>>
> >   long now = millis();
> >   if (now - lastMsgTime > 1000) {  //1초 간격
> >     lastMsgTime = now;
> >     // 초음파 센서 값을 읽어옵니다.
> >     float sensorValue = readUltrasonicSensor();
> >     char sensorString[8];
> >     dtostrf(sensorValue, 1, 2, sensorString);
> >     client.publish("user1/esp32/ultra", sensorString);
> >   }
> > }
>>
> > float readUltrasonicSensor() {
> >   // 트리거 핀을 10 마이크로초 동안 HIGH로 설정하여 초음파를 발사합니다.
> >   digitalWrite(trigPin, HIGH);
> >   delayMicroseconds(10);
> >   digitalWrite(trigPin, LOW);
>>
> >   // 에코 핀에서 펄스의 지속 시간을 측정합니다.
> >   pinMode(echoPin, INPUT);
> >   float duration = pulseIn(echoPin, HIGH);
>>
> >   // 소리의 속도를 기준으로 거리를 계산합니다.(343m/s로 가정)
> >   float distance = duration * 0.0343 / 2.0;
>>
> >   return distance;
> > }
>> ```
>> 소스코드를 보면 조금 이해가 안되는 부분이 몇 가지 있다. 우선 이 부분이다.   
>> ```C++
>> WiFiClient espClient;
>> PubSubClient client(espClient);
>> ```
>> 하나씩 알아보자면,
>> * WiFiClient는 클래스명으로, Wi-Fi 네트워크 연결 관리, TCP/IP 통신 처리, 데이터 송수신 기능 제공 등의 역할을 한다.
>> * PubSubClient는 mqtt 클라이언트를 구현하기 위한 라이브러리이다. MQTT 브로커와의 연결 관리, MQTT 메시지 발행 및 구독, QoS 수준 설정, 유지 연결(ping) 기능 제공 등의 역할을 한다.   
>>
>> 그리고 또 다음으로 알아볼 부분은 reconnect 함수 부분이다.   
>> ```C++
> > void reconnect() {
> >   // 연결이 될 때까지 반복
> >   while (!client.connected()) {
> >     Serial.print("MQTT 연결 시도 중...");
> >     // 랜덤 클라이언트 ID 생성
> >     String clientId = "ESP32Client-";
> >     clientId += String(random(0xffff), HEX);
> >     Serial.print("클라이언트 ID: ");
> >     Serial.println(clientId);
> >     // 연결 시도
> >     if (client.connect(clientId.c_str())) {
> >       Serial.println("연결됨");
> >     } else {
> >       Serial.print("실패, rc=");
> >       Serial.print(client.state());
> >       Serial.println(" 5초 후 다시 시도");
> >       // 5초 대기 후 다시 시도
> >       delay(5000);
> >     }
> >   }
> > }
>> ```
>> 위 코드를 보면, 우선 clientId, 즉 클라이언트의 ID를 "ESP32Client-" + "0~0xffff 사이 랜덤 값" 으로 설정하고 그 ID로 연결을 시도한다. if문의 내용은 clientId를 문자열로 파싱하여 connect, 즉, 연결을 시도하고 연결에 성공 시 알려준다. 연결이 되지 않았다면 5초 후 다시 시도한다 알리고 다시 연결을 시도한다.   
>>
>> 이러한 함수를 사용하는 이유는 만약 MQTT 브로커와의 연결이 끊겼을 때 자동으로 재연결을 시도할 수 있도록 하기 위함이다. 네트워크 환경이 불안정한 환경에서 IoT 장치가 동작할 때 매우 유용하다.   
>>
>> 다음 소스코드이다.
>> ```C++
> >  long now = millis();
> >   if (now - lastMsgTime > 1000) {  //1초 간격
> >     lastMsgTime = now;
> >     // 초음파 센서 값을 읽어옵니다.
> >     float sensorValue = readUltrasonicSensor();
> >     char sensorString[8];
> >     dtostrf(sensorValue, 1, 2, sensorString);
> >     client.publish("user1/esp32/ultra", sensorString);
> >   }
> > }
>> ```
>> 위 코드는 주기적으로 초음파 센서 값을 읽어와 MQTT 브로커에 발행하는 기능을 구현해 둔 소스코드이다.   
>> * long now = millis(); : 우선 프로그램 시작 후 경과 시간을 ms(밀리초) 단위로 불러온다.
>> * if (now - lastMsgTime > 1000) : 현재 시간 now와 이전 메시지 발행 시간 lastMsgTime의 차이가 1000보다 크면, 즉 매 초마다 조건문 내부의 코드를 실행시킨다.
>> * float sensorValue = readUltrasonicSensor(); : readUltrasonicSensor() 함수를 이용해 초음파 센서에서 측정한 값을 sensorValue에 대입한다.
>> * dtostrf(sensorValue, 1, 2, sensorString); : dtostrf() 함수는 부동 소수점 숫자를 문자열로 변환한다. dtostrf() 함수는 네 개의 인자를 받는데, 순서대로 나열하면 아래와 같다.
>>   * 변환활 부동 소수점 값
>>   * 전체 길이(최소 자리수)
>>   * 소수점 이하 자리수
>>   * 결과 문자열을 저장할 배열   
>> * 따라서 위 코드는 sensorValue의 값을 받아와 소수점 이하 두 자리까지 문자열로 변환하여 sensorString 배열에 저장해주는 것이다.
>> * client.publish("user1/esp32/ultra", sensorString); : 그렇게 변환한 sensorString 값을 "user1/esp32/ultra" 토픽에 발행해준다.
>> 
>> 이렇게 간단하게 소스코드를 분석해 봤다. 그럼 이제 실행도 해보자.   
>> 
>> ※토픽의 이름을 예제 그대로 쓰면 같은 이름의 토픽 사용자와 메시지 발행이 겹칠 수도 있으니 자신만의 고유한 토픽 이름을 쓰도록 하자.   
>>
>> 우선 실행을 위해 준비해야 할 과정이 있는데, 바로 MQTT 클라이언트 앱 설치 및 세팅이다. 본인은 "IoT MQTT Panel"이라는 앱을 사용하였다. 아래는 세팅 과정이다.   
>> ![KakaoTalk_20240514_174648918](https://github.com/KimIl0207/SmartDevice/assets/163235003/38e6d865-8d5d-49c8-a27c-1b33f8a4a675)   
>> 앱을 처음 실행 시 위와 같은 화면이 뜬다. 가운데 버튼을 눌러주자.   
>> ![KakaoTalk_20240514_174648918_01](https://github.com/KimIl0207/SmartDevice/assets/163235003/0c67773a-756d-4561-b3f0-fe7ddd989f42)   
>> 대충 위와 같이 세팅해주고 CREATE 버튼을 눌러주자.   
>> ![KakaoTalk_20240514_174648918_02](https://github.com/KimIl0207/SmartDevice/assets/163235003/b0fb1780-b522-44c5-9c65-ad029c5ddc06)   
>> 그리고 목록에서 방금 만든 친구를 누르면 위와 같은 화면이 뜬다. ADD PANEL 버튼을 눌러주자.   
>> ![KakaoTalk_20240514_174648918_03](https://github.com/KimIl0207/SmartDevice/assets/163235003/6589746c-3385-4f31-9b51-3f7188a6ace7)   
>> Text Log를 선택해주자.   
>> ![KakaoTalk_20240514_174648918_04](https://github.com/KimIl0207/SmartDevice/assets/163235003/f63f236d-a295-498b-a6f9-176155632a4d)   
>> 위와 같이 세팅해주고 CREATE 버튼을 눌러주자. (토픽 이름은 임의로 설정했다.)   
>> ![KakaoTalk_20240514_174648918_05](https://github.com/KimIl0207/SmartDevice/assets/163235003/61c3caaa-399a-4225-ae2d-e3585d907439)   
>> 이제 위와 같이 초음파 센서의 값을 표시해주는 위젯이 생겼다. 그럼 이제 esp32에 소스코드를 업로드 하고 실행해보자.   

https://github.com/KimIl0207/SmartDevice/assets/163235003/4c77d944-8791-46b5-a27b-830438f8b832

>> 잘 작동되는 것을 확인 할 수 있다.
## *느낀점*
>> 매주 매주 새로운 기술들을 배울 때마다 신기해서 두근두근거린다. 이 강의를 다 듣고 집에 나만의 IoT를 설치 할 수 있게 되면 삶의 질이 달라지지 않을까 하는 생각도 하게 된다.