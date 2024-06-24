스마트 디바이스 수업 14주차
========================
* 목차
  * [JSON](#json)
    * [JSON이란?](#json이란)
    * [JSON 디코딩, 인코딩](#json-디코딩-인코딩)
  * [실습 후기](#실습-후기)
-------------------------
## *JSON*
> ### **JSON이란?**
>> JSON(JavaScript Object Notation)은 데이터를 저장하고 전송하기 위한 경량의 데이터 교환 형식이다. 사람이 읽고 쓰기 쉽고, 기계가 파싱하고 생성하기 쉬운 구조를 가지고 있다. JSON은 주로 웹 애플리케이션에서 서버와 클라이언트 간에 데이터를 교환하는 데 사용된다. 주요 특징으로는,
>> * 텍스트 기반: JSON은 텍스트 형식으로 작성되므로 사람이 쉽게 읽을 수 있다.
>> * 키-값 쌍: 데이터를 키-값 쌍으로 표현한다.
>> * 데이터 구조: 객체와 배열을 사용하여 데이터를 구조화 한다.
>> 정도가 있다. 문법은
>> * 객체: 중괄호'{}'로 묶여 있으며, 키-값 쌍으로 구성된다.
>> ```JSON
>> {
>>     "name": "John",
>>     "age": 30,
>>     "city": "New York"
>> }
>> ```
>> * 배열: 대괄호 '[]'로 묶여있으며, 값의 목록을 포함한다.
>> ```JSON
>> [
>>     "apple",
>>     "banana",
>>     "cherry"
>> ]
>> ```
>> * 키: 문자열로 표현되며, 항상 큰따옴표'""'로 감싸야 한다.
>> * 값: 문자열, 숫자, 객체, 배열, bool값, 'null' 등을 사용할 수 있다.
>> 정도가 있다.
> ### **JSON 디코딩, 인코딩**
>> 우선 아두이노 IDE에서 Arduinojson이라는 라이브러리를 설치해준다.
>> ![image](https://github.com/KimIl0207/SmartDevice/assets/163235003/8f3ae314-ce99-49ad-8409-a0cc57344c14)   
>> 이제 아래 순서를 따라와보자. 먼저, JSON 디코딩부터다.
>> 1. 버퍼사이즈 계산: [이 사이트](https://arduinojson.org/v6/assistant/#/)에 접속해서 Processor, Mode, Input type을 설정해준다.
>> ![image](https://github.com/KimIl0207/SmartDevice/assets/163235003/6304b182-1eb8-4190-9733-6827b812dc4b)   
>> 2. 예제에 있는 Json 데이터를 입력해준다. 예제 데이터는 다음과 같다.
>> ```JSON
> > {
> >   "token_type":"bearer",
> >     "access_token":"c281d73b097",
> >     "expires_in":43199,
> >     "refresh_token":"0a0c90af08f",
> >     "refresh_token_expires_in":5184000,
> >     "scope":"account_email profile"
> > }
>> ```
>> ![스크린샷 2024-06-24 205212](https://github.com/KimIl0207/SmartDevice/assets/163235003/460ced95-3ece-4df2-b36f-7f90fa3de40d)   
>> 3. 권장 버퍼 크기를 확인해준다.
>> ![image](https://github.com/KimIl0207/SmartDevice/assets/163235003/30eebb3f-9ba2-4f91-97dd-00fcbd3e3684)
>> 
>> 다음으로, 예제코드를 보자.
>> ```C++
> > #include <ArduinoJson.h>
> > void setup() {
> >   // Initialize serial port
> >   Serial.begin(115200);
> >   while (!Serial) continue;
> >   delay(3000);
> >   // JSON 문서 할당
> >   //
> >   // 괄호 안의 200은 메모리 풀의 용량(바이트)입니다.
> >   // JSON 문서와 일치하도록 이 값을 변경하는 것을 잊지 마십시오.
> >   // https://arduinojson.org/v6/assistant 를 사용하여 용량을 계산합니다.
> >   StaticJsonDocument<256> doc;
> >   // StaticJsonDocument<N>은 스택에 메모리를 할당합니다.
> >   // 힙에 할당하는 DynamicJsonDocument로 대체할 수 있습니다.
> >   // DynamicJsonDocument doc(200);
> >   // JSON 입력 문자열.
> >   char json[] = R"rawliteral({
> >     "token_type":"bearer",
> >     "access_token":"c281d73b097",
> >     "expires_in":43199,
> >     "refresh_token":"0a0c90af08f",
> >     "refresh_token_expires_in":5184000,
> >     "scope":"account_email profile"
> >   })rawliteral";
> >   Serial.println(json);
> >   // Deserialize the JSON document
> >   DeserializationError error = deserializeJson(doc, json);
> >   // Test if parsing succeeds.
> >   if (error) {
> >     Serial.print(F("deserializeJson() failed: "));
> >     Serial.println(error.f_str());
> >     return;
> >   }
> >   // Fetch values.
> >   const char* access_token = doc["access_token"];
> >   const char* refresh_token = doc["refresh_token"];
> >   long expires_in = doc["expires_in"];
> >   // Print values.
> >   Serial.print("Access token : ");
> >   Serial.println(access_token);
> >   Serial.print("Refresh token : ");
> >   Serial.println(refresh_token);
> >   Serial.print("Expire time : ");
> >   Serial.println(expires_in);
> > }
> > void loop() {
> >   // not used in this example
> > }
>> ```
>> 입력 후 실행해보면, 
>> ![image](https://github.com/KimIl0207/SmartDevice/assets/163235003/05a8f28c-85ba-4bac-9c73-4a6f219df011)   
>> 위와 같이 JSON문자열의 데이터가 파싱되어 각각의 값으로 출력되는 것을 확인할 수 있다. 다음으로는 JSON 인코딩을 해보자.
>> 1. 이번에는 Serialize를 선택해주자.
>> ![image](https://github.com/KimIl0207/SmartDevice/assets/163235003/15792dee-37be-4f2c-b269-11e51ec43eef)   
>> 2. 소스코드는 다음과 같다.
>> ```C++
> > #include <ArduinoJson.h>
>>
> > void setup() {
> >   // Initialize Serial port
> >   Serial.begin(115200);
> >   while (!Serial) continue;
>>
> >   delay(3000);
>>
> >    // JSON 문서 할당
> >    //
> >    // 괄호 안의 200은 이 문서에 할당된 RAM입니다.
> >    // 요구 사항에 맞게 이 값을 변경하는 것을 잊지 마십시오.
> >    // https://arduinojson.org/v6/assistant를 사용하여 용량을 계산합니다.
> >   StaticJsonDocument<256> doc;
>>
> >    // StaticJsonObject는 스택에 메모리를 할당하고,
> >    // 힙에 할당하는 DynamicJsonDocument로 대체할 수 있습니다.
> >    //
> >    // DynamicJsonDocument doc(200);
>>
> >    // 문서에 값 추가
> >   doc["object_type"] = "text";
> >   doc["text"] = "텍스트 영역입니다. 최대 " + String(200)+ "자 표시 가능합니다.";
>>
> >   doc["link"]["web_url"]  = "https://developers.kakao.com";
> >   doc["link"]["mobile_web_url"] = "https://developers.kakao.com";
>>
> >   doc["button_title"] = "바로 확인";
>>
> >   String jsonString ;
> >   String jsonPretyString ;
>>
> >   // 최소화된 JSON을 생성하여 직렬 포트로 보냅니다.
> >   //
> >   serializeJson(doc, jsonString);
> >   Serial.println(jsonString);
> >   // The above line prints:
> >   /*
> >    { "object_type": "text", "text": "텍스트 영역입니다. 최대 200자 표시 가능합니다.", "link": { "web_url": "https://developers.kakao.com", "mobile_web_url": "https://developers.kakao.com" }, "button_title": "바로 확인" }
> >   */
>>
> >   // Start a new line
> >   Serial.println();
>>
> >   // prettified JSON을 생성하고 직렬 포트로 보냅니다.
> >   //
> >   serializeJsonPretty(doc, jsonPretyString);
> >   Serial.println(jsonPretyString);
> >   /*
> >    {
> >         "object_type": "text",
> >         "text": "텍스트 영역입니다. 최대 200자 표시 가능합니다.",
> >         "link": {
> >             "web_url": "https://developers.kakao.com",
> >             "mobile_web_url": "https://developers.kakao.com"
> >         },
> >         "button_title": "바로 확인"
> >     }
> >   */
> > }
>>
> > void loop() {
> >   // not used in this example
> > }
>> ```
>> 3. 실행결과
>> ![image](https://github.com/KimIl0207/SmartDevice/assets/163235003/de49cc0e-fee3-4212-b6c3-7be63a306def)   
>> 주어진 data를 JSON 문자열로 출력해주는 모습을 확인할 수 있다. 
>> 
>> 이번에는 저번 챕터에서 했던 코드를 수정해볼 것이다. 소스코드는 다음과 같다.
>> ```C++
> > #include <WiFi.h>
> > #include <HTTPClient.h>
> > #include <ArduinoJson.h>
>>
> > const char* ssid = "Your_SSID";          // 사용하는 WiFi 네트워크 이름 (SSID)
> > const char* password = "Your_Password";  // 사용하는 WiFi 네트워크 비밀번호
>>
> > const String rest_api_key = "REST API KEY";
> > String access_token = "ACCESS TOKEN";
> > String refresh_token = "REFRESH TOKEN";
>>
> > #define MsgSendInterval 3600  // 60 * 60 초, 즉 한시간 간격으로 전송
> > long timeout = 3600;          //시간을 초로 나타냄
> > int sensorValue = 0;
> > int sensorPin = 34;
>>
> > void setup() {
> >   Serial.begin(115200);
>>
> >   WiFi.begin(ssid, password);
> >   Serial.println("Connecting");
> >   while (WiFi.status() != WL_CONNECTED) {
> >     Serial.print(".");
> >     delay(1000);
> >   }
> >   Serial.print("\nConnected to WiFi : ");
> >   Serial.println(WiFi.localIP());
> > }
> > void loop() {
> >   if (timeout++ > MsgSendInterval)  // 1시간(60 * 60)에 1번씩 전송
> >   {
> >     if (isAccessTokenExpired() == true) {
> >       if (update_access_token() == false) {
> >         Serial.println("Access token update failed");
> >       }
> >     }
> >     sensorValue = analogRead(sensorPin);
> >     send_message();
> >     timeout = 0;
> >   }
>>
> >   delay(1000);
> > }
>>
>>
> > // str문자열에서 start_string와 end_string사이의 문자열을 추출하는 함수
> > /*
> > String extract_string(String str, String start_string, String end_string)
> > {
> >   int index1 = str.indexOf(start_string) + start_string.length();
> >   int index2 = str.indexOf(end_string, index1);
> >   String value = str.substring(index1, index2);
> >   return value;
> > }
> > */
>>
> > bool isAccessTokenExpired() {
> >   HTTPClient http;
> >   bool returnVal = true;
>>
> >   StaticJsonDocument<100> doc;
> >   /*
> > curl -v -X GET "https://kapi.kakao.com/v1/user/access_token_info" \
> >   -H "Authorization: Bearer ${ACCESS_TOKEN}"
> > */
> >   if (!http.begin("https://kapi.kakao.com/v1/user/access_token_info")) {
> >     Serial.println("\nfailed to begin http\n");
> >   }
> >   http.addHeader("Authorization", "Bearer " + access_token);
>>
> >   int httpCode = http.GET();
>>
> >   // httpCode will be negative on error
> >   if (httpCode > 0) {
> >     // file found at server
> >     if (httpCode == HTTP_CODE_OK) {
> >       String payload = http.getString();
> >       Serial.println(payload);
> >       // Deserialize the JSON document
> >       DeserializationError error = deserializeJson(doc, payload);
> >       long expire_time = doc["expires_in"];
> >       Serial.println(expire_time);
> >       if (expire_time > 0) {
> >         returnVal = false;
> >       } else {
> >         returnVal = true;
> >       }
> >     }
> >   } else {
> >     Serial.printf("[HTTP] GET... failed, error: %s\n",
> >                   http.errorToString(httpCode).c_str());
> >   }
> >   http.end();
> >   return returnVal;
> > }
>>
> > void send_message() {
> >   HTTPClient http;
>>
> >   StaticJsonDocument<300> doc;
>>
> >   String url = "https://kapi.kakao.com/v2/api/talk/memo/default/send";
> >   if (!http.begin(url)) {
> >     Serial.println("\nfailed to begin http\n");
> >   }
>>
> >   http.addHeader("Authorization", "Bearer " + access_token);
> >   http.addHeader("Content-Type", "application/x-www-form-urlencoded");
>>
> >   int http_code;
> >   /* 카카오톡 default 템플릿
> >    template_object={
> >         "object_type": "text",
> >         "text": "텍스트 영역입니다. 최대 200자 표시 가능합니다.",
> >         "link": {
> >             "web_url": "https://developers.kakao.com",
> >             "mobile_web_url": "https://developers.kakao.com"
> >         },
> >         "button_title": "바로 확인"
> >     }
> >     */
> >   doc["object_type"] = "text";
> >   doc["text"] = "토양 센서 값 :" + String(sensorValue);
> >   //doc["link"]["web_url"] = "https://www.naver.com";
> >   JsonObject obj = doc.createNestedObject();
> >   doc["link"] = obj;
>>
> >   String data;
> >   // Generate the minified JSON and send it to the Serial port.
> >   //
> >   serializeJson(doc, data);
> >   Serial.println(data);
>>
> >   http_code = http.POST("template_object=" + data);
> >   Serial.print("HTTP Response code: ");
> >   Serial.println(http_code);
>>
> >   String response;
> >   if (http_code > 0) {
> >     response = http.getString();
> >     Serial.println(response);
> >   }
>>
> >   http.end();
> > }
>>
> > /*
> > curl -v -X POST "https://kauth.kakao.com/oauth/token" \
> >  -H "Content-Type: application/x-www-form-urlencoded" \
> >  -d "grant_type=refresh_token" \
> >  -d "client_id=${REST_API_KEY}" \
> >  -d "refresh_token=${USER_REFRESH_TOKEN}"
> > */
> > bool update_access_token() {
> >   HTTPClient http;
> >   bool retVal = false;
> >   StaticJsonDocument<400> doc;
>>
> >   String url = "https://kauth.kakao.com/oauth/token";
> >   String nrefresh_token = "";
> >   if (!http.begin(url)) {
> >     Serial.println("\nfailed to begin http\n");
> >   }
> >   http.addHeader("Content-Type", "application/x-www-form-urlencoded");
> >   int http_code;
> >   String data = "grant_type=refresh_token&client_id=" + rest_api_key + "&refresh_token=" + refresh_token;
> >   Serial.println(data);
> >   http_code = http.POST(data);
> >   Serial.print("HTTP Response code: ");
> >   Serial.println(http_code);
>>
> >   String response;
> >   if (http_code > 0) {
> >     response = http.getString();
> >     Serial.println(response);
>>
> >     // Deserialize the JSON document
> >     DeserializationError error = deserializeJson(doc, response);
>>
> >     const char* atoken = doc["access_token"];
> >     const char* rtoken = doc["refresh_token"];
>>
> >     Serial.print("Access token : ");
> >     Serial.println(atoken);
> >     Serial.print("New refresh token : ");
> >     Serial.println(rtoken);
>>
> >     access_token = atoken;
> >     //만료 1개월전부터 갱신되므로 data가 없을 수도 있음
> >     if (rtoken != NULL) {
> >       refresh_token = rtoken;
> >     }
>>
> >     retVal = true;
> >   } else {
> >     retVal = false;
> >   }
> >   http.end();
> >   return retVal;
> > }
>> ```
>> 위 코드에서 달라진 점은, data를 파싱해줄 때 기존에는 String에 문자열을 +로 더해 JSON 값을 만들었지만, 이번에는 JSON 라이브러리를 이용해서 doc함수를 통해 JSON으로 data를 인코딩하여 넘겨준 것을 확인할 수 있다. 실행결과는 이전 챕터의 것과 동일하다.
## *실습 후기*
>> 확실히 String 변수에 이것저것 +로 문자열을 더해주는 것보단, 이런 라이브러리 기능들을 이용하는게 정신건강에 좋은 것 같다. 그리고 JSON 데이터를 다룰 일이 앞으로 많을 것으로 예상되는데 이번 챕터는 그런 때를 위해 도움이 많이 되는 것 같다.
