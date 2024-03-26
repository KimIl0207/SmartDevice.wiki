스마트 디바이스 수업 3주차
========================
* 목차
  * [ESP32 Devkit](#esp32-devkit)
    * [ESP32](#esp32)
  * [실습](#실습)
    * [디지털 출력을 이용해 LED 깜빡이기](#디지털-출력을-이용해-led-깜빡이기)
    * [아날로그 출력을 이용해 LED 깜빡이기](#아날로그-출력을-이용해-led-깜빡이기)
    * [디지털 입력을 이용해 LED 켜보기](#디지털-입력을-이용해-led-켜보기)
    * [아날로그 입력을 통한 LED 조작해보기](#아날로그-입력을-통한-led-조작해보기)
  * [후기](#마치며...)
    * [실습](#실습을-하고-난-후)
    * [보고서](#보고서-작성-중-느낀점)
-------------------------
## *ESP32 Devkit*
> ### **ESP32**
>> ![image](https://github.com/KimIl0207/SmartDevice/assets/163235003/ad643850-7345-4fad-b39b-acf7c71b2d82)   
>> ESP32 Devkit의 간략한 구성도이다. 사진을 보면 빨간 박스로 표시된 부분이 I/O(입출력)이 가능한 핀들인데, 즉 EN, VIN, 3V3, GND 및 입력 전용핀(34, 35, 36, 39)를 제외한 모든 핀들이다.   
EN, VIN, 3V3, GND 핀을 간략하게 설명하자면   
> * **EN** : ESP32 칩의 전원을 활성화 또는 비활성화 하는데 사용되는 핀.
> * **VIN** : "Voltage IN"의 약자로, 외부 전원 공급원에서 칩에 전원을 공급하기 위해 사용되는 핀. 주로 5V의 전원을 제공함.
> * **3V3** : 3.3V 전원을 제공하는 핀. 보드의 다른 부분에 전원을 공급하거나 외부 장치에 3.3V 전원을 제공하는데 사용될 수 있음. ESP32 내부 회로에는 직접 연결되지 않음.
> * **GND** : "Ground"의 약자로, 전기적으로 차단되어 있지 않은 신호의 리턴 경로로 사용됨. 즉, 전원 공급 및 데이터 통신 시스템에서 사용되는 공통 접지 포인트.   
>> 오늘 실습은 이 정도만 알아도 진행할 수 있다.   
## *실습*
> ### **디지털 출력을 이용해 LED 깜빡이기**
>> 저번에는 내장 LED로 깜빡이는 실습을 했었다. 이번에는 ESP32 확장 실드와 led 모듈을 이용해 LED를 깜빡이는 실습을 해보자.   
>> ![image](https://github.com/KimIl0207/SmartDevice/assets/163235003/3d2f003b-e672-42a4-8534-0db080ae62d0)   
>> 모듈 연결은 위와 같이 해준다. (※유의점 : 케이블을 연결할 때에, 모듈의 S, V, G와 확장 실드의 S, V, G 핀을 맞춰서 잘 껴줘야 한다.)   
>> 소스코드는 다음과 같다.
>> ```C++
>> const int ledPin = 4; //led 핀 번호 설정
>> 
>> void setup() {
>>   pinMode(ledPin, OUTPUT); //ledPin을 출력으로 설정
>> }
>> 
>> void loop() {
>>   digitalWrite(ledPin, HIGH); // led 켜기
>>   delay(1000); // 1초 기다리기
>>   digitalWrite(ledPin, LOW); // led 끄기
>>   delay(1000); // 1초 기다리기
>> }
>> ```
>> 이제 이 코드를 업로드 하고 실행하면 결과는 다음과 같다.

https://github.com/KimIl0207/SmartDevice/assets/163235003/f7b8148e-5dd6-46b4-9507-64e58bc9c06a   

>> 1초마다 켜졌다 꺼졌다 반복하는 것을 볼 수 있다.   
> ### **아날로그 출력을 이용해 LED 깜빡이기**
>> 다음 실습은 위에서 했던 것과 다르게 아날로그 출력을 이용해보자. 근데 이 킷으로 아날로그 출력을 어떻게 하는걸까? 잠깐 알아보고 넘어가보도록 하자.   
>> ![image](https://github.com/KimIl0207/SmartDevice/assets/163235003/d67cc5bf-f745-4f5e-b9b6-e71657e43552)   
>> 디지털 신호로 아날로그 출력을 만드는 방법에는 PWM(Pulse Width Modulation)이라는 기술이 적용된다. "펄스 폭 변조" 라는 이름처럼, 디지털 신호의 주파수는 그대로 두고 펄스의 폭을 변조하여 아날로그 신호를 모방하는 것이다.   
>> 그러면 실습으로 넘어가보자. 우선 소스코드다.
>> ```C++
>> const int ledPin = 4; //4라는 숫자는 GPIO 4를 의미한다.
>> 
>> void setup() {
>>   pinMode(ledPin, OUTPUT); // ledPin 출력모드
>> }
>> 
>> void loop() {
>>   //led 밝기 증가 for문
>>   for(int i = 0; i <= 255; i++) { // i <= 255인 이유는 아날로그 출력의 범위가 0~255이기 때문이다.
>>     analogWrite(ledPin, i);
>>     delay(15);
>>   }
>>   //led 밝기 감소 for문
>>   for(int i = 255; i >= 0; i--) {
>>     analogWrite(ledPin, i);
>>     delay(15);
>>   }
>> }
>> ```

https://github.com/KimIl0207/SmartDevice/assets/163235003/b43a6061-a515-462a-a93f-0cdf249f282a

>> 위와 같은 결과가 나온다. 전기신호가 0과 1밖에 없는데 PWM과 함께하니 저렇게 아날로그 출력처럼 보이게 됐다.
> ### **디지털 입력을 이용해 LED 켜보기**
>> 이번에는 디지털 입력을 통해 led를 켜보자. 이번에는 아까 모듈들에 더해 버튼 모듈을 사용해 볼 것이다.
>> ![image](https://github.com/KimIl0207/SmartDevice/assets/163235003/96c4a519-870f-4bf8-9d60-e62e384407ee)   
>> 연결은 위와 같이 해준다. (S, V, G 순서 꼭 잘 맞추자.)   
>> 소스 코드는 다음과 같다.
>> ```C++
>> const int ledPin = 4; //led핀 번호
>> const int buttonPin = 33; //버튼 핀 번호
>> int buttonState = 0; //버튼 상태를 읽기 위한 변수
>> 
>> void setup() {
>>   pinMode(ledPin, OUTPUT); // ledPin 출력
>>   pinMode(buttonPin, INPUT); // buttonPin 입력
>> }
>> 
>> void loop() {
>>   // 버튼의 상태를 읽는다.
>>   buttonState = digitalRead(buttonPin);
>>   //버튼이 눌렸는지 확인한다. 눌렸다면 buttonState = LOW.
>>   if(buttonState == LOW) {
>>     digitalWrite(ledPin, HIGH);
>>   } else {
>>     digitalWrite(ledPin, LOW);
>>   }
>> }
>> ```

https://github.com/KimIl0207/SmartDevice/assets/163235003/1302997e-d236-4466-936b-0a54b24eee75

>> 결과는 위와 같다. 버튼을 누르니 불빛이 들어온다.   
> ### **아날로그 입력을 통한 LED 조작해보기**
>> 이번에는 아날로그 입력을 통해 LED에 불빛을 내보자. 우선 아날로그 신호를 디지털 신호로 바꿔줄 ADC가 필요하다. 우리가 사용 중인 ESP32 Devkit에는 ADC1과 ADC2 채널이 있는데, 그 표는 다음과 같다.
>> ![image](https://github.com/KimIl0207/SmartDevice/assets/163235003/731a76d7-cd19-4224-8a06-c55a10e60163)   
>> 참고로 Wi-Fi 사용 중에는 ADC2 채널을 사용할 수 없다.   
>> ![image](https://github.com/KimIl0207/SmartDevice/assets/163235003/b6520507-3498-49eb-9d47-ab5132191056)   
>> 위 사진은 아날로그 입력이 가능한 핀들을 그림으로 나타낸 것이다.
>> 이제 실습으로 넘어가보자. 이번엔 입력 모듈을 버튼 모듈 말고 가변 저항 모듈을 사용할 것이다.
>> ![image](https://github.com/KimIl0207/SmartDevice/assets/163235003/0c738681-2e65-4561-90d6-3b0f23865de8)   
>> 연결은 위와 같이 해준다. 아래는 소스코드다.
>> ```C++
>> const int ledPin = 4; //led핀 번호
>> const int potPin = 34; //가변저항 핀 번호
>> int potValue = 0; //가변저항 값 저장하는 변수
>> 
>> void setup() {
>>   pinMode(ledPin, OUTPUT); // ledPin 출력
>>   pinMode(potPin, INPUT); // potPin 입력
>> }
>> 
>> void loop() {
>>   potValue = analogRead(potPin);
>>   analogWrite(ledPin, map(potValue, 0, 4095, 0, 255));
>>   delay(100);
>> }
>> ```
>> 잠깐, 소스코드에 처음 보는 듯한 함수가 있다. 바로 'map()'함수다. 위 소스코드에서는 map 함수를 통해 범위가 0-4095인 가변저항을 아날로그 입력 범위인 0-255의 비율에 맞게 맞춰준다.

https://github.com/KimIl0207/SmartDevice/assets/163235003/d7d20bb1-308c-426c-8617-4fdba3f98116

>> 위는 결과 영상이다. 가변저항 레버를 돌려주니 그에 따라 led에 불빛이 들어오는 것을 볼 수 있다. 낮은 저항에서는 약하게, 높은 저항에서는 강하게 빛난다.
## *마치며...*
> ### **실습을 하고 난 후**
>> 오늘은 4가지 실습을 진행해 보았다. 중점적으로 볼 것은 아날로그 신호를 디지털 신호로, 디지털 신호를 아날로그 신호로 바꿔줬던 PWM이다. 누가 고안했는지는 몰라도 상당히 머리가 좋았을 것이다. 디지털 신호의 펄스 폭을 변조해서 아날로그 신호로 바꾸는 방법을 생각을 해냈으니 말이다. 덕분에 후대 사람인 우리는 편하게 이런 기능들을 사용할 수 있어 고마울 따름이다. 그리고 내가 입력한 신호가 출력으로 나타나는 것도 상당히 신기한 경험이었다. 뭔가 하나를 만들어낸 기분이다.
> ### **보고서 작성 중 느낀점**
>> 이번주는 실습내용이 많아서 그런지 같은 틀을 4번 쓰면 돼서 편했다. 좀 더 예쁘게 만들어보고 싶은데, 아직은 힘들다.