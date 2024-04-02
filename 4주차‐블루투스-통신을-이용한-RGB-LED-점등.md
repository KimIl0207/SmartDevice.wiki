스마트 디바이스 수업 4주차
========================
* 목차
  * [블루투스 통신](#블루투스-통신)
    * [블루투스(Bluetooth)란?](#블루투스bluetooth란)
  * [실습](#실습)
    * [RGB LED 불빛 내기](#rgb-led-불빛-내기)
    * [블루투스 통신 해보기](#블루투스-통신-해보기)
    * [BLE를 통한 RGB 제어](#ble를-통한-rgb-제어)
  * [마치며](#마치며)
    * [실습에 관해](#실습에-관해)
    * [보고서 작성](#보고서-작성)
-------------------------
## *블루투스 통신*
> ### **블루투스(Bluetooth)란?**
>> 블루투스(Bluetooth)는 짧은 거리에서 데이터를 무선으로 주고 받을 수 있도록 하는 기술로, 주로 개인 전자기기 간에 편리한 연결을 제공한다. 이 기술은 주파수 허용 범위 내에서 무선으로 통신할 수 있는 장치들 사이에 안전하고 안정적인 통신을 제공한다.   
>> 블루투스는 무선 통신을 위해 라디오 기파를 사용하는데, 기본적으로 2.4 ~ 2.485GHz 주파수 대역을 이용하며, 이 주파수 대역은 ISM(Industrial, Scientific, Medical) 주파수 대역으로 알려져 있다.   
>> 블루투스 통신은 여러 단계를 거치는데,
>> * 1. 스캐닝 : 주변에 있는 다른 블루투스 장치를 탐색하기 위한 스캐닝.
>> * 2. 연결 요청 및 응답 : 통신 장치 간에 연결 설정을 위해 요청 및 응답을 실행. 이 과정에서 각 장치는 서로의 블루투스 주소를 교환하여 연결을 설정.
>> * 3. 채널 할당 : 통신을 위해 사용할 주파수 채널을 동적으로 결정함. 주변 환경에 따른 무선 잡음이나 간섭을 피하기 위함.
>> * 4. 데이터 전송 : 장치 간에, 일련의 비트로 나타내어지는 데이터들을 주고 받는다. 이 때, 주파수 변조 및 다중 액세스 기술을 사용한다.(안정성)
>> * 5. 오류 검출 및 재전송 : 데이터 전송 중 발생할 수 있는 오류 검출 및 필요한 경우 재전송을 수행하여 데이터의 정확성 보장.   
>>
>> 위와 같은 단계들을 거쳐 통신이 이루어진다고 볼 수 있다.
## *실습*
> ### **RGB LED 불빛 내기**
>> 이번에는 RGB LED의 색을 바꾸는 실습을 해보자.   
>> ![image](https://github.com/KimIl0207/SmartDevice/assets/163235003/faeb8f5b-f9d3-4b5e-a37f-b163afc588d5)   
>> 회로 연결은 위와 같이 해준다.   
>> 소스 코드는 다음과 같다.   
>> ```C++ 
>> #define RED_PIN 4 // 빨간색 핀
>> #define GREEN_PIN 15 // 초록색 핀
>> #define BLUE_PIN 2 // 파란색 핀
>> 
>> void setup() {
>>   pinMode(RED_PIN, OUTPUT);
>>   pinMode(GREEN_PIN, OUTPUT);
>>   pinMode(BLUE_PIN, OUTPUT);
>> 
>>   //모든 핀을 HIGH로 설정해서 LED를 꺼진 상태로 초기화
>>   digitalWrite(RED_PIN, HIGH);
>>   digitalWrite(GREEN_PIN, HIGH);
>>   digitalWrite(BLUE_PIN, HIGH);
>> }
>> 
>> 
>> void loop() {
>>   // 빨간 빛 내기
>>   analogWrite(RED_PIN, 0);
>>   analogWrite(GREEN_PIN, 255);
>>   analogWrite(BLUE_PIN, 255);
>>   delay(1000);
>> }
>> ```
>> 실행 결과는 다음과 같다. (RGB : 0, 255, 255이므로 빨간색 불이 들어온다.)(RGB 값을 조절해주면 다른 색을 낼 수 있다.)   

https://github.com/KimIl0207/SmartDevice/assets/163235003/31f97352-591b-41c7-9834-b1028009c0ff   
  
> ### **블루투스 통신 해보기**
>> 이번에는 블루투스를 통해 ESP32와 휴대폰 간에 통신을 해보자.
>> 소스코드는 다음과 같다.
>> ```C++
>> #include "BluetoothSerial.h" // 블루투스 통신을 위한 헤더 include
>> 
>> const char *pin = "1234";
>> 
>> String device_name = "Ex-BT-Device-Slave"; // 블루투스 디바이스를 검색할 때 사용할 이름
>> 
>> #if !defined(CONFIG_BT_ENABLED) || !defined(CONFIG_BLUEDROID_ENABLED)
>> #error Bluetooth is not enabled! Please run `make menuconfig` to and enable it
>> #endif
>> 
>> #if !defined(CONFIG_BT_SPP_ENABLED)
>> #error Serial Bluetooth not available or not enabled. It is only available for the ESP32 chip.
>> #endif
>> 
>> BluetoothSerial SerialBT;
>> 
>> void setup() {
>>   Serial.begin(115200); 
>>   SerialBT.begin(device_name); //Bluetooth device name
>>   Serial.printf("The device with name \"%s\" is started.\nNow you can pair it with Bluetooth!\n", device_name.c_str());
>>   //Serial.printf("The device with name \"%s\" and MAC address %s is started.\nNow you can pair it with Bluetooth!\n", device_name.c_str(), SerialBT.getMacString()); // Use this after the MAC method is implemented
>>   #ifdef USE_PIN
>>     SerialBT.setPin(pin);
>>     Serial.println("Using PIN");
>>   #endif
>> }
>> 
>> void loop() {
>>   if (Serial.available()) {
>>     SerialBT.write(Serial.read());
>>   }
>>   if (SerialBT.available()) {
>>     Serial.write(SerialBT.read());
>>   }
>>   delay(20);
>> }
>> ```
>> 위 소스코드를 ESP32에 업로드 후 블루투스에 연결해주자. 그러기 위해서 써야 하는 앱이 하나 있는데,   
>> ![image](https://github.com/KimIl0207/SmartDevice/assets/163235003/c80811df-8ed6-4243-928e-d623b0aa8a25)   
>> 바로 이 친구다.  
>> 설치를 했다면, 다음은 페어링을 해야 한다.   
>> ![KakaoTalk_20240402_170552350](https://github.com/KimIl0207/SmartDevice/assets/163235003/4dbd15dc-57d3-44c8-a2a2-3958c65101cb)   
>> 우선 블루투스 설정에서 자신이 설정한 블루투스 디바이스 이름에 맞는 기기를 연결해준다.   
>> ![KakaoTalk_20240402_170552350_01](https://github.com/KimIl0207/SmartDevice/assets/163235003/29904bd6-bccf-4e82-9f96-4f0fd3160879)   
>> 다음은 앱을 실행 후 Device 탭에 들어간다.   
>> ![KakaoTalk_20240402_170552350_02](https://github.com/KimIl0207/SmartDevice/assets/163235003/3434d360-ea04-4ce1-ba92-7647afd8ec1b)   
>> 그 후 내가 설정한 이름에 맞는 기기를 선택해준다.   
>> ![KakaoTalk_20240402_170552350_03](https://github.com/KimIl0207/SmartDevice/assets/163235003/3761de6e-e40e-40fa-9d6e-2ae5aee93877)   
>> 다음과 같이 안내 메시지가 뜬다면 연결 완료. 이제 메시지를 주고 받을 수 있다.   
>> ![image](https://github.com/KimIl0207/SmartDevice/assets/163235003/32a2ed92-0a3a-4156-a0ff-ad971610b84f)   
>> ![KakaoTalk_20240402_171123626](https://github.com/KimIl0207/SmartDevice/assets/163235003/0a7caaa2-dcae-442e-87d7-e207b49d92bd)   
>> ![KakaoTalk_20240402_171123626_01](https://github.com/KimIl0207/SmartDevice/assets/163235003/c20eb18e-021c-450c-b119-0551fb433bb2)   
>> ![image](https://github.com/KimIl0207/SmartDevice/assets/163235003/29e243b5-b222-4cfe-bff1-f5ca9a1aa092)   
>> 위 사진과 같이 서로 상호작용이 가능한 것을 알 수 있다.   
> ### **BLE를 통한 RGB 제어**   
>> 이번에는 BLE 통신을 통해 RGB 제어 실습을 해보자. (모듈 연결은 [RGB LED 불빛 내기](#rgb-led-불빛-내기) 참조)   
>> 우선, 소스코드는 다음과 같다.   
>> ```C++
>> //라이브러리를 가져옵니다.
> > #include <BLEDevice.h>
> > #include <BLEServer.h>
> > #include <BLEUtils.h>
> > #include <BLE2902.h>
> > //서비스와 특성에 대한 UUID를 정의합니다.
> > #define SERVICE_UUID        "3dbddde6-097f-4efd-8608-3ec53da927b8"
> > #define RGB_CHARACTERISTIC_UUID "f1409e3f-08a1-40a5-a7e7-b314f977debe"
> > #define NOTYFY_CHARACTERISTIC_UUID "df935766-ce24-45c9-a16b-0563ad69517c"
> > //RGB LED에 사용될 핀 번호를 정의합니다
> > #define RED_PIN   4
> > #define GREEN_PIN 15
> > #define BLUE_PIN  2
> > //BLE 관련 객체를 선언합니다.
> > BLEServer *pServer; //BLE 서버 객체
> > BLEService *pService; // BLE 서비스 객체
> > BLECharacteristic *pRGBCharacteristic = NULL; //BLE 특성 객체
> > BLECharacteristic* pCharacteristic = NULL; //BLE 특성 객체
> > //RGB 값을 저장할 변수들을 초기화합니
> > int redValue = 0;
> > int greenValue = 0;
> > int blueValue = 0;
> > //BLE 특성에 대한 콜백 클래스를 정의합니다.
> > class MyCallbacks : public BLECharacteristicCallbacks {
> >   //특성의 값을 읽어와 RGB 값을 파싱하고 LED를 제어합니다.
> >   void onWrite(BLECharacteristic *pCharacteristic) {
> >     String value = pCharacteristic->getValue().c_str(); //특성의 값을 문자열로 읽어옵니다.
> > 
> >     // 값이 유효한 경우에만 처리
> >     if (value.length() > 0) {
> >       // RGB 값을 파싱하여 각각의 변수에 저장
> >       int delimiterPos1 = value.indexOf(',');
> >       int delimiterPos2 = value.lastIndexOf(',');
> > 
> >       if (delimiterPos1 != -1 && delimiterPos2 != -1 \
> >              && delimiterPos2 < value.length() - 1) {
> >         redValue = value.substring(0, delimiterPos1).toInt();
> >         greenValue = value.substring(delimiterPos1 + 1, delimiterPos2).toInt();
> >         blueValue = value.substring(delimiterPos2 + 1).toInt();
> > 
> >         // RGB 값을 LED의 밝기로 변환하여 제어합니다.
> >         analogWrite(RED_PIN, 255 - redValue);
> >         analogWrite(GREEN_PIN, 255 - greenValue);
> >         analogWrite(BLUE_PIN, 255 - blueValue);
> >       }
> >     }
> >   }
> > };
> > 
> > void setup() {
> >   // BLE 초기화하고 이름을 "RGB LED Control"로 설정합니다
> >   BLEDevice::init("RGB LED Control");
> >   pServer = BLEDevice::createServer();
> >   pService = pServer->createService(SERVICE_UUID);
> >   
> >   // RGB 특성 생성 및 설정
> >   pRGBCharacteristic = pService->createCharacteristic(
> >     RGB_CHARACTERISTIC_UUID,
> >     BLECharacteristic::PROPERTY_WRITE
> >   );  
> >   pRGBCharacteristic->setCallbacks(new MyCallbacks());
> > 
> >   // Notify/Indicate 특성 생성 및 설정
> >   pCharacteristic = pService->createCharacteristic(
> >                       NOTYFY_CHARACTERISTIC_UUID,
> >                       BLECharacteristic::PROPERTY_NOTIFY |
> >                       BLECharacteristic::PROPERTY_INDICATE
> >                     );
> >     // Create a BLE Descriptor
> >   pCharacteristic->addDescriptor(new BLE2902());
> > 
> >   // 서비스를 서버에 추가
> >   pService->start();
> > 
> >   // BLE 광고 시작
> >   BLEAdvertising *pAdvertising = pServer->getAdvertising();
> >   pAdvertising->start();
> > 
> >     // 모든 핀을 HIGH로 설정하여 LED를 꺼진 상태로 초기화합니다.
> >   digitalWrite(RED_PIN, HIGH);
> >   digitalWrite(GREEN_PIN, HIGH);
> >   digitalWrite(BLUE_PIN, HIGH);
> > }
> > 
> > void loop() {
> >   // RGB 값을 16진수 형태로 변환하여 Notify
> >   char hexValue[8]; 
> >   sprintf(hexValue, "#%02X%02X%02X", redValue, greenValue, blueValue);
> >   //Notify 특성의 값을 hexValue로 설정합니다.
> >   pCharacteristic->setValue(hexValue); 
> >   pCharacteristic->notify(); //Notify를 통해 값을 전달합니다.
> > 
> >   delay(100);  // 알림 간격을 조절할 수 있습니다.
> > }
>> ```
>> 소스 코드 중 UUID를 정의하는 부분에서는 소스코드 그대로가 아닌, [이 사이트](https://www.uuidgenerator.net/version4)에서 UUID를 생성해준 후 넣어주는 것이 좋다.   
>> 이번에는 다른 앱을 사용할 것이다.   
>> ![image](https://github.com/KimIl0207/SmartDevice/assets/163235003/46fdace0-97cd-4e48-8334-dd0c478b31d1)   
>> nRF Connect for Mobile 이라는 앱을 깔아주자.   
>> ![KakaoTalk_20240402_174222188](https://github.com/KimIl0207/SmartDevice/assets/163235003/8926fdca-606c-4902-88fe-52d4f5eacf95)   
>> ![KakaoTalk_20240402_174222188_01](https://github.com/KimIl0207/SmartDevice/assets/163235003/3eacc9d0-17ca-4a3d-beab-fe9bcb897ec6)   
>> ![KakaoTalk_20240402_174222188_02](https://github.com/KimIl0207/SmartDevice/assets/163235003/9af45953-b764-4fd6-a295-d4412f9ea46b)   
>> ![KakaoTalk_20240402_174222188_03](https://github.com/KimIl0207/SmartDevice/assets/163235003/5b2f12c4-557e-4789-9190-d19e8324f294)   
>> 위와 같은 과정을 거쳐서 값을 입력해주면   
>> ![KakaoTalk_20240402_174350262](https://github.com/KimIl0207/SmartDevice/assets/163235003/e1f7da89-1301-4fa7-9afc-b243ab7bfb6b)   
>> 위와 같이 LED가 빨간색으로 점등된다. 수치를 각각 0,255,0 / 0,0,255 로 수정하여 입력해주면   
>> ![KakaoTalk_20240402_174439138](https://github.com/KimIl0207/SmartDevice/assets/163235003/dde551e7-f893-46a4-baa8-cf680da670d6)   
>> ![KakaoTalk_20240402_174439138_01](https://github.com/KimIl0207/SmartDevice/assets/163235003/de616504-013b-4337-a908-08bdd5ea76d3)   
>> 위 사진들과 같이 각각 초록색, 파란색으로 LED가 점등 됨을 확인 할 수 있다.   
## *마치며*
> ### **실습에 관해**
>> 신기하다. 블루투스로 휴대폰과 ESP32를 연결해서 제어할 수 있다는 것이 정말 신기하다. 물론, 아직 소스코드에 대한 이해는 잘 되지 않지만, 이 부분은 앞으로 차차 공부해 나가면 이해 할 수 있을 것 같다.   
> ### **보고서 작성**
>> 오늘은 뭔가 사진을 넣을 일이 전보다 더 많았는데, IMG태그의 기능들을 공부해서 적절한 크기로 배치 할 수 있게 해야겠다.