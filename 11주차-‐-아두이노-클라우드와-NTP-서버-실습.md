스마트 디바이스 수업 11주차
========================
* 목차
  * [아두이노 클라우드와 NTP서버](#아두이노-클라우드와-ntp서버)
    * [아두이노 클라우드란?](#아두이노-클라우드란)
    * [NTP 서버란?](#ntp서버란)
  * [기본세팅](#기본세팅)
    * [아두이노 클라우드](#아두이노-클라우드)
  * [실습](#실습)
    * [아두이노 클라우드를 이용한 LED 제어 및 온습도 센서값 읽기](#아두이노-클라우드를-이용한-led-제어-및-온습도-센서값-읽기)
    * [비고](#비고)
    * [NTP 서버를 이용한 OLED 디스플레이 시계](#ntp-서버를-이용한-oled-디스플레이-시계)
  * [실습 후기](#실습-후기)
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
>> 이번에는 아두이노 클라우드를 이용해 LED 제어 및 온습도 센서값을 읽어서 표시해주는 실습을 해볼 것이다. 우선 연결은 다음과 같이 해준다.   
>> ![image](https://github.com/KimIl0207/SmartDevice/assets/163235003/50b080f2-c464-464c-a2c4-3633602e993b)   
>> 다음은 소스코드이다.
>> ```C++
> > #include "thingProperties.h"
> > #include "DHT.h"
>>
> > int led_pin = 23;
> > int dh11_pin = 13;
>>
> > DHT dht(dh11_pin, DHT11);
>>
> > void setup() {
> >   pinMode(led_pin, OUTPUT);
> >   dht.begin();
> >   // Initialize serial and wait for port to open:
> >   Serial.begin(9600);
> >   // This delay gives the chance to wait for a Serial Monitor without blocking if none is found
> >   delay(1500);
>>
> >   // Defined in thingProperties.h
> >   initProperties();
>>
> >   // Connect to Arduino IoT Cloud
> >   ArduinoCloud.begin(ArduinoIoTPreferredConnection);
>>
> >   /*
> >      The following function allows you to obtain more information
> >      related to the state of network and IoT Cloud connection and errors
> >      the higher number the more granular information you’ll get.
> >      The default is 0 (only errors).
> >      Maximum is 4
> >   */
> >   setDebugMessageLevel(2);
> >   ArduinoCloud.printDebugInfo();
> > }
>>
> > void loop() {
> >   ArduinoCloud.update();
> >   // Your code here
> >   // Read temperature as Celsius (the default)
> >   temperature = dht.readTemperature();
>>
> >   // Check if any reads failed and exit early (to try again).
> >   if (isnan(temperature)) {
> >     Serial.println(F("Failed to read from DHT sensor!"));
> >     return;
> >   }
> >   
> >   Serial.print(F("Temperature: "));
> >   Serial.println(temperature);
> >   
> >   delay(1000);
> > }
>>
> > /*
> >   Since LedState is READ_WRITE variable, onLedStateChange() is
> >   executed every time a new value is received from IoT Cloud.
> > */
> > void onLedStateChange()  {
> >   // Add your code here to act upon LedState change
> >   Serial.print("LED state is changed : ");
> >   Serial.println(led_state);
> >   if (led_state) {
> >     digitalWrite(led_pin, HIGH);
> >   }
> >   else {
> >     digitalWrite(led_pin, LOW);
> >   }
> > }
>> ```
>> 소스코드를 업로드에 성공 했다면, 제어 및 값 확인을 위한 대시보드도 만들어보도록 하자.
>> 1. 우선 대시보드를 새로 하나 만들자.
>> ![image](https://github.com/KimIl0207/SmartDevice/assets/163235003/41789215-13ed-42b3-bc02-5dd34c69b5da)
>> 2. 편집모드로 들어가서 ADD 버튼을 눌러준다. "Switch" 위젯을 선택해준다
>> ![image](https://github.com/KimIl0207/SmartDevice/assets/163235003/077a2b51-d526-4bf2-a536-5e07bc4490e2)
>> 3. 이름은 적당히 지어주고, "Link Variable" 버튼을 눌러서 디바이스 및 변수를 선택하여 연결해준다.
>> ![image](https://github.com/KimIl0207/SmartDevice/assets/163235003/ec2d9917-0190-4470-8ccc-76b6cad38f86)
>> ![image](https://github.com/KimIl0207/SmartDevice/assets/163235003/03469bfe-0772-4fdd-92f3-dd38c821fb45)
>> 4. 다음은 온도를 모니터링할 Chart 위젯을 추가하여준다.
>> ![image](https://github.com/KimIl0207/SmartDevice/assets/163235003/ba98326b-9d7a-495c-b469-d16136efaf40)
>> ![image](https://github.com/KimIl0207/SmartDevice/assets/163235003/3a923cb0-0e83-432e-8b82-78862dfd6385)
>> ![image](https://github.com/KimIl0207/SmartDevice/assets/163235003/e4408e11-1419-419f-96db-f946cf571a38)   
>> 5. 그리고 결과를 확인해준다.

https://github.com/KimIl0207/SmartDevice/assets/163235003/ed3ac958-e8fd-418c-a68c-307953fe03c3

>> 잘 실행되는 모습이다.
> ### **비고**
>> 실습 과정에서 조금 사소한 에러들을 마주쳤는데, 이에 대해 조금 적어보려 한다.
>> 1. 포트를 찾지 못하는 에러가 나타나면, 보통 컴퓨터에 켜둔 다른 IDE가 그 포트를 사용중일 수 있으니 확인해보자. 본인은 그것때문에 30분정도 날려먹었다.
>> 2. SSID와 OPTIONAL_PASS 변수도 잘 설정해주자. 왜 연결이 안되나 했더니, 핫스팟도 안켜놓고 SSID와 PASSWORD를 핫스팟의 것으로 설정해둬서 실행이 안됐었다.
>> 
>> 위에 사항들 정도만 유의해도 충분히 쉬운 실습이다.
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
## *실습 후기*
>> 아두이노 클라우드가 조금 속을 썩였다. 자꾸 포트를 못 찾길래 뭐가 문젠가 했더니, IDE에서 이미 포트를 사용중이어서 아두이노 클라우드에서 그 포트를 사용하지 못했던 것이었다. 그래서 IDE를 종료해주니 업로드도 잘 되고 실행도 잘 되었다. 다만, 학교에서 처음 만들 때 네트워크를 내 핫스팟으로 잡아둬서 그 부분을 집 WiFi로 변경해줬어야 했는데 깜빡해서 거기서 또 시간이 걸렸다. 그래도 이번 실습을 통해서 이 ESP32를 어떻게 활용할 지 가닥이 잡혔다. 이제 집을 모던 하우스로 바꿀 시간이 된 것 같다.