스마트 디바이스 수업 10주차
========================
* 목차
  
-------------------------
## *아두이노 클라우드와 NTP서버*
> ### **아두이노 클라우드란?**
>> 아두이노 클라우드란, 아두이노 보드를 인터넷에 연결하여 원격으로 데이터를 모니터링 하고 제어할 수 있게 해주는 클라우드 기반 서비스다. 이를 통해 IoT 프로젝트를 쉽게 구현할 수 있다. 주요 기능은 다음과 같다.
>> * 데이터 수집 및 모니터링: 센서 데이터를 클라우드에 실시간으로 업로드 하고, 대시보드를 통해 데이터를 시각적으로 모니터링 할 수 있다.
>> * 원격 제어: 원격으로 아두이노 보드를 제어할 수 있으며, 이를 통해 가정 자동화 시스템이나 원격 제어 장치를 쉽게 구현할 수 있다.
>> * 자동화: 조건에 따라 자동으로 동작하도록 트리거를 설정할 수 있다. (ex: 특정 온도에 도달하면 알림을 받거나 장치를 켜고 끄는 기능)
>> * 통합 개발 환경(IDE): 웹 기반 IDE를 통해 어디서나 코드를 작성, 컴파일, 업로드할 수 있다.
>> * API: REST API를 제공하여 다양한 프로그래밍 언어와의 통합이 가능하다.   
>> 
>> (출처 : GPT 답변)
>> 이처럼, 많은 기능들을 포함하고 있어 IoT 개발에 유용하게 쓸 수 있는 툴이라고 할 수 있다.
> ### **NTP서버란?**
>> NTP(Network Time Protocol) 서버는 네트워크 상의 컴퓨터들이 시간을 동기화할 수 있도록 해주는 서버이다. 매우 정확한 시간 동기화를 제공하며, 이를 통해 네트워크 상의 모든 장치가 동일한 시간을 유지할 수 있게 해준다. NTP 서버가 참조하는 시간 소스는 주로 GPS, 원자 시계 등 아주 정확한 소스들을 참조한다. 주요 기능 및 장점으로는,
>> * 시간 동기화: 네트워크에 연결된 모든 장치가 동일한 시간을 유지하여, 로그 파일의 타임스탬프, 스케줄링, 데이터 통신 등에서 일관성을 유지할 수 있다.  
>> * 신뢰성: 계층 구조(hierarchical structure)를 통해 시간이 전달되며, 상위 계층(예: stratum 0)에 있는 서버는 매우 정확한 시간 소스를 참조한다.
>> * 보안: NTP는 보안 기능을 제공하여 시간 정보를 안전하게 전달할 수 있다.   
>> 
>> (출처 : GPT 답변)
>>
>> 이와 같이, NTP 서버를 통해 우리는 정확한 시간을 가져와 사용할 수 있게 된다.   
## *기본세팅*
> ### **아두이노 클라우드**
>> 1. 우선 [이 사이트](https://cloud.arduino.cc/)에 접속하여 Sign In 해준다. 그 후 우측 상단에 구름모양 버튼 클릭.
>> ![image](https://github.com/KimIl0207/SmartDevice/assets/163235003/599a6638-0aee-454e-8f69-f743be381762) 
>> ![image](https://github.com/KimIl0207/SmartDevice/assets/163235003/fce713ab-2452-4cff-b083-792edf2b9ab7)   
>> 2. 다음으로, Thing tab에서 "Create Thing" 버튼을 클릭해준다. (처음 들어갔다면 아무것도 없고 버튼이 보일 것이다.)
>> ![image](https://github.com/KimIl0207/SmartDevice/assets/163235003/7b474979-b1e2-4cb4-9583-d855397b37ef)
>> 3. 프로젝트의 이름을 입력하고, "Add Variable" 버튼을 클릭해준다.
>> ![image](https://github.com/KimIl0207/SmartDevice/assets/163235003/32e45ab1-27f1-4cf9-992d-2e535c434c76)
>> 4. LED 상태 제어를 위한 led_state 변수를 추가해준다.
>> ![image](https://github.com/KimIl0207/SmartDevice/assets/163235003/38b53e1b-8e4c-4172-b029-f8b318a80062)
>> 5. 온습도 센서를 모니터링하기 위한 temperature 변수도 추가해준다.
>> ![image](https://github.com/KimIl0207/SmartDevice/assets/163235003/e41b926d-517a-4c34-886a-c35125118a4e)
>> 6. "Associated Device" 섹션에 "Select Device" 버튼을 클릭해준다.
>> ![image](https://github.com/KimIl0207/SmartDevice/assets/163235003/7b8da1ab-5c0f-4175-a500-e7ddf46e41d1)
>> 7. "Set Up New Device"를 선택한 뒤, "Third party device"를 클릭해준다.
>> ![image](https://github.com/KimIl0207/SmartDevice/assets/163235003/c172ea7e-1dc2-4c18-ada5-9de49e29a252)
>> ![image](https://github.com/KimIl0207/SmartDevice/assets/163235003/d9262c07-569f-4b56-8fc0-c758d1a3e84e)
>> 8. ESP32를 선택하고, 아래 메뉴에서 "DOIT ESP32 DEVKIT V1"을 선택해준다. 그리고 디바이스 이름을 정해주고 다음으로 진행한다.
>> ![image](https://github.com/KimIl0207/SmartDevice/assets/163235003/6dadde53-e129-4b9c-ac2f-8acf4b25a8a1)
>> ![image](https://github.com/KimIl0207/SmartDevice/assets/163235003/257e4266-849e-4309-9622-39970234530a)
>> 9. 디바이스 ID 및 보안키를 받게 된다. 이 정보는 이 화면에서만 확인이 가능하므로 무조건 저장해두자.
>> ![image](https://github.com/KimIl0207/SmartDevice/assets/163235003/363df31d-cfa6-4676-aacd-9946e2a633ab)
>> 10. Network 세션에 "Configure" 버튼을 클릭한다.
>> ![image](https://github.com/KimIl0207/SmartDevice/assets/163235003/187b535c-3371-4435-bd6c-aec7807204d5)
>> 11. 네트워크 이름, 암호 및 아까 저장해둔 보안키를 입력하고 "Save" 버튼을 누른다.
>> ![image](https://github.com/KimIl0207/SmartDevice/assets/163235003/f28ca6d7-5de5-408d-8099-dc5892688dfa)
>> 12. "Sketch" 탭에서 자동으로 생성된 스케치 파일을 볼 수 있다. 일반적인 .ino 파일과 구조가 같으나, 네트워크 및 클라우드 연결을 위한 몇 가지 추가 코드가 있다.
>> ![image](https://github.com/KimIl0207/SmartDevice/assets/163235003/395b3ff9-63d5-4a43-92ba-5d4017fd855f)
>> 13. 추가적으로, USB 포트에 연결된 디바이스에 코드를 업로드 하려면 아래 떠있는 메시지에서 "Learn More" 버튼을 클릭해서 추가적인 설치 과정을 해줘야 한다. 페이지에 나와있는대로 따라하면 된다.
>> ![image](https://github.com/KimIl0207/SmartDevice/assets/163235003/1862b09e-a671-459a-a2a2-cc36293331fe)
## *실습*
> ### **아두이노 클라우드를 이용한 LED 제어 및 온습도 센서값 읽기**
>> 
> ### **NTP 서버를 이용한 OLED 디스플레이 시계**
>> NTP 서버를 이용해서 OLED 디스플레이 시계를 만들어 볼 것이다. 우선 연결은 다음과 같이 해주자. 
>> ![image](https://github.com/KimIl0207/SmartDevice/assets/163235003/5ad2e640-d1bc-4719-af68-77c1aeaa0351)   
>> 그리고, 라이브러리도 설치해줘야 한다. "Adafruit_SSD1306" 및 "Adafruit_GFX" 라이브러리를 설치해주자. 다음은 소스코드이다.
>> ```C++
> > #include <Adafruit_GFX.h>
> > #include <Adafruit_SSD1306.h>
>>
> > #define SCREEN_WIDTH 128
> > #define SCREEN_HEIGHT 32
>>
> > Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, -1);
>>
> > void setup() {
> >   Serial.begin(9600);
>>
> >   // OLED 디스플레이 초기화
> >   if (!display.begin(SSD1306_SWITCHCAPVCC, 0x3C)) {
> >     Serial.println("SSD1306 오류");
> >     while (true);
> >   }
>>
> >   // OLED 디스플레이 클리어
> >   display.clearDisplay();
> > }
>>
> > void loop() {
> >   // "Hello, World!"를 크기가 다른 세 개의 텍스트로 표시
> >   display.clearDisplay();
> >   
> >   // 크기 6의 폰트로 텍스트 표시
> >   display.setTextSize(1);
> >   display.setTextColor(WHITE);
> >   display.setCursor(0, 0);
> >   display.println("Hello, World!");
>>
> >   // 크기 8의 폰트로 텍스트 표시
> >   display.setTextSize(2);
> >   display.setTextColor(WHITE);
> >   display.setCursor(0, 15);
> >   display.println("Hello, World");
>>
> >   display.display();
> >   delay(2000);
> > }
>>```
>> 위 소스코드는 우선 "Hello World!"라는 문자열을 OLED 디스플레이에 출력해주는 코드이다. 이걸로 우선 OLED 모듈이 잘 작동하는지부터 확인해보자.
>> ![image](https://github.com/KimIl0207/SmartDevice/assets/163235003/02bcbb98-68cb-41da-9a7e-4d88138eeb37)   
>> (잘 출력되는 모습.)
>> 다음은 이제 시계를 표시해줄 소스코드이다.
>> ```C++
> > #include <WiFi.h>  // WiFi 통신을 위한 라이브러리
> > #include <time.h>  // 시간과 관련된 함수를 위한 라이브러리
>>
> > #include <Adafruit_GFX.h>      // 디스플레이를 위한 그래픽 라이브러리
> > #include <Adafruit_SSD1306.h>  // SSD1306 OLED 디스플레이를 위한 라이브러리
> > // SSD1306 디스플레이 객체 초기화
> > Adafruit_SSD1306 display = Adafruit_SSD1306(128, 32, &Wire, -1);
>>
> > const char* ssid = "Your_SSID";          // 여기에 사용하는 WiFi 네트워크 이름 (SSID)을 입력하세요
> > const char* password = "Your_Password";  // 여기에 사용하는 WiFi 네트워크 비밀번호를 입력하세요
>>
> > int GMTOffset = 60 * 60 * 9;  // 시간 오프셋 설정, 한국은 UTC/GMT +9입니다.
> > int daylightOffset = 0;       // 국가에서 서머타임을 사용하는 경우 오프셋 값을 설정하세요.
>>
> > const String weekDays[7] = { "Sun", "Mon", "Tue", "Wed", "Thu", "Fri", "Sat" };  // 요일 이름 배열
>>
> > void setup() {
> >   Serial.begin(115200);  // 디버깅을 위한 시리얼 통신 시작
>>
> >   // SSD1306 디스플레이 초기화
> >   if (!display.begin(SSD1306_SWITCHCAPVCC, 0x3C)) {
> >     Serial.println(F("SSD1306 초기화 실패"));
> >     while (1)
> >       ;  // 디스플레이 초기화에 실패하면 프로그램 실행 중지
> >   }
>>
> >   delay(2000);                  // 2초 동안 대기
> >   display.clearDisplay();       // 디스플레이 지우기
> >   display.setTextSize(1);       // 텍스트 크기를 1로 설정
> >   display.setCursor(0, 0);      // 커서 위치를 디스플레이 왼쪽 위 모서리로 설정
> >   display.setTextColor(WHITE);  // 텍스트 색상을 흰색으로 설정
>>
> >   WiFi.begin(ssid, password);  // 제공된 SSID와 비밀번호를 사용하여 WiFi 네트워크에 연결
> >   while (WiFi.status() != WL_CONNECTED) {
> >     delay(1000);
> >     Serial.println("Connecting...");
> >   }
>>
> >   Serial.println("Connected to Wi-Fi!");
> >   // 시간 설정을 위한 NTP 서버 설정
> >   configTime(GMTOffset, daylightOffset, "pool.ntp.org", "time.nist.gov");
> > }
>>
>>
> > void loop() {
>>
> >   // 현재 시간 가져오기
> >   time_t rawtime = time(nullptr);
> >   struct tm* timeinfo = localtime(&rawtime);
>>
> >   // 시리얼 모니터에 날짜 출력
> >   Serial.print(timeinfo->tm_mday);
> >   Serial.print("/");
> >   Serial.print(timeinfo->tm_mon + 1);
> >   Serial.print("/");
> >   Serial.print(timeinfo->tm_year + 1900);
>>
> >   Serial.print(" ");
>>
> >   // 시리얼 모니터에 시간 출력
> >   Serial.print("Time: ");
> >   Serial.print(timeinfo->tm_hour);
> >   Serial.print(":");
> >   Serial.print(timeinfo->tm_min);
> >   Serial.print(":");
> >   Serial.println(timeinfo->tm_sec);
>>
> >   // OLED 디스플레이 초기화
> >   display.clearDisplay();
> >   display.setTextSize(3);
> >   display.setTextColor(WHITE);
> >   display.setCursor(0, 0);
>>
> >   // 시간 출력
> >   if (timeinfo->tm_hour < 10)
> >     display.print("0");
> >   display.print(timeinfo->tm_hour);
>>
> >   display.print(":");
>>
> >   if (timeinfo->tm_min < 10)
> >     display.print("0");
> >   display.print(timeinfo->tm_min);
>>
> >   display.print(":");
>>
> >   // 초 출력
> >   display.setTextSize(2);
> >   display.setCursor(102, 5);
>>
> >   if (timeinfo->tm_sec < 10)
> >     display.print("0");
> >   display.print(timeinfo->tm_sec);
>>
> >   // 날짜 출력
> >   display.setTextSize(1);
> >   display.setCursor(0, 25);
> >   display.print(timeinfo->tm_mday);
> >   display.print("/");
> >   display.print(timeinfo->tm_mon + 1);
> >   display.print("/");
> >   display.print(timeinfo->tm_year + 1900);
>>
> >   display.print(" ");
> >   display.print(weekDays[timeinfo->tm_wday]);
>>
> >   // 디스플레이에 표시
> >   display.display();
>>
> >   delay(1000);
> > }
>> ```
>> 실행 결과는 다음과 같다.

https://github.com/KimIl0207/SmartDevice/assets/163235003/76484e22-e0e2-46cf-8c10-b451c6c4b8ac

>> 시계가 잘 작동 되는 것을 확인할 수 있다.