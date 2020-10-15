# Request란 무엇인가?

TCP/IP 안에 있는 프로토콜과 마찬가지로 HTTP에서는 서버와 클라이언트 간의 통신이 이루어진다. Request란, 클라이언트가 서버로 텍스트와 이미지 등과 같은 리소스가 필요하다고 요구하는 것을 말한다.

HTTP 통신에 있어서 반드시 클라이언트 측으로부터 통신이 시작되며, 서버는 리퀘스트를 받지 않고서는 응답을 보내지 않는다.

# Request 송신 방법

리퀘스트 메세지는 `Method, URI, Protocol Version, Request Header Field, Entity`로 구성되어 있다.

### Request Message Example
```
POST /form/entry HTTP/1.1
Host: hackr.jp
Connection: keep-alive
Content-Type: application/x-www-form-urlencoded
Content-Length: 16

name=ueno&age=37
```

Method: POST <br>
URI: /form/entry <br> 
Protocol Version: HTTP/1.1 <br>
Request Header Field: Host:hackr.jp ~ Content-Length: 16 <br>
Entity: name=ueno&age=37 <br>

위의 예시와 같은 형식으로 서버는 Request를 받게 된다. 이 때 URI(Request URI)는 여러 종류로 나타날 수 있다.
```
모든 URI를 리퀘스트 URI에 포함시킴
  GET http://hackr.jp/index.htm HTTP/1.1

Host 헤더 필드에 네트워크 로케이션을 포함
  Get /index.htm HTTP/1.1
  Host: hackr.jp

특정 리소스가 아닌 서버 자신에게 리퀘스트를 보냄
  OPTIONS * HTTP/1.1
```

세부적으로 들어가보자.

HTTP/1.1 에서 사용할 수 있는 메소드부터 살펴보자

### Method
|메소드|설명|
|:---:|:---:|
|GET|리소스취득|
|POST|엔티티 바디 전송|
|PUT|파일 전송|
|HEAD|메세지 헤더 취득|
|DELETE|파일 삭제|
|OPTIONS|서포트하고 있는 메소드 문의|
|TRACE|경로 조사|
|CONNECT|프록시에의 터널링 요구|


- GET 리퀘스트 URI로 식별된 리소스를 가져올 수 있도록 한다. 서버는 Response 시에 리소스가 텍스트이면 그대로 반환, CGI와 같은 프로그램이면 실행한 결과를 돌려준다. `너가 갖고있는 걸 내놔!`
  ```
  1.
    GET /index.html HTTP/1.1
    Host: www.hackr.jp

  2.
    GET /index.html HTTP/1.1
    Host: www.hackr.jp
    If-Modified-Since: Thu. 12 Jul 2012 07:30:0 GMT
  ```

- POST 엔티티를 전송하기 위해 사용한다. `정보를 알려줄게!`
  ```
  POST /submit.cgi HTTP/1.1
  Host: www.hackr.jp
  Content-Length: 1560 # 1560 바이트 데이터
  ```

- PUT 파일을 전송하기 위해 사용. ftp와 같이 리퀘스트에 포함된 엔티티를 리퀘스트 URI로 지정한 곳에 보존하도록 요구한다. `이 파일을 줄게!`
  ```
  PUT /example.html HTTP/1.1
  Host: www.hackr.jp
  Content-type: text/html
  Content-Length: 1560
  ```

- HEAD 메세지의 헤더(body는 x)만을 취득하기 위해 사용한다. 보통 URI의 유효성과 리소스 갱신 시간을 확인하기 위해 사용함. `그 정보가 유효한지 알려줘!`
  ```
  HEAD /index.html HTTP/1.1
  Host: www.hackr.jp
  ```

- DELETE 파일을 삭제하기 위해 사용한다. PUT과 반대로 작동. `그 파일 지워!`
  ```
  DELETE /example.html HTTP/1.1
  Host: www.hackr.jp
  ```

- OPTIONS 제공하는 메소드가 무엇인지 파악하기 위해 사용 `어떤 명령이면 들어줄래?`
  ```
  OPTIONS * HTTP/1.1
  Host: www.hackr.jp
  ```

- TRACE Web서버에 접속해서 자신에게 통신을 되돌려 받는 루프백을 발생시킨다. 보통 Max-Forwards 헤더 필드를 추가한다. 거의 사용하지 않음. `이 다음에 무슨일이 일어날까나...?`
  ```
  TRACE / HTTP/1.1
  Host: hackr.jp
  Max-Forwards: 2
  ```

- CONNECT 프록시에 터널 접속 확립을 요구함으로써 TCP 통신을 터널링 시키기 위해 사용한다. `잠깐 지나갈게!`
  ```
  CONNECT proxy.hackr.jp:8080 HTTP/1.1
  Host: proxy.hackr.jp
  ```

---

# Request Message

HTTP 메세지는 아래의 구조를 가지고 있다.

|메세지헤더|
|:---:|
|개행문자[CR+LF]|
|메세지바디|

### 메세지 헤더
- `리퀘스트라인 + 리퀘스트 헤더 필드 + 일반 헤더 필드 + 엔티티 헤더 필드 + 그 외` 로 이루어져있다.

### 메세지 바디
- HTTP 통신의 기본 단위이며, 옥텟 시퀀스(8비트)로 구성된다.

### 엔티티
- Payload(부가물)로 전송되는 정보로, 엔티티 헤더 필드와 엔티티 바디로 구성된다.

### 트랜스퍼 코딩
HTTP 통신에서는 리퀘스트를 보낸 리소스 전부에서 엔티티 바디의 전송이 완료되지 않으면 브라우저에 표시되지 않는다. 이 때 엔티티를 `압축`해서 보내거나 `분해`해서 보낼 수 있다.
- 압축: 콘텐츠 코딩
  - gzip(GNU zip)
  - compress(UNIX의 표준압축)
  - deflate(zlib)
  - identity(인코딩없음)
- 분해: 청크전송코딩
  - 엔티티 바디를 덩어리로 분해한다. 청크 사이즈를 16진수로 사용하여 단락을 표시하고 엔티티 바디 끝에는 (CR+LF)를 추가한다.
  - 청크전송된 엔티티는 디코딩해야한다.

### 콘텐츠 네고시에이션
같은 콘텐츠이지만 여러 페이지를 지닌 웹페이지가 있다. (구글의 한국어/영어 버전 등) 이러한 구조를 콘텐츠 네고시에이션(content negotiation)이라고 한다. 이 때 제공하는 리소스를 언어와 문자세트, 인코딩 방식을 기준으로 판단한다. 콘텐츠 네고시에이션을 위해서는 아래의 헤더 필드를 리퀘스트에 포함시켜야 한다.ㅣ
- Accept
- Accept-Charset
- Accept-Encoding
- Accept-Language
- Content-Language