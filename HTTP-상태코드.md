# HTTP 상태코드

IANA가 현재 공식 HTTP 상태 코드 레지스트리를 관리한다.

모든 HTTP 응답 코드는 5개의 클래스로 구분된다.

- 1xx(정보): 요청을 받았으며 프로세스를 계속한다.
- 2xx(성공): 요청을 성공적으로 받았으며 인식햇고 수용하였다.
- 3xx(리다이렉션): 요청 완료를 위해 추가 작업 조치가 필요하다.
- 4xx(클라이언트 오류): 요청의 문법이 잘못되었거나 요청을 처리할 수 없다.
- 5xx(서버 오류): 서버가 명백히 유효한 요청에 대해 충족을 실패했다.

---

### 정보응답

`100 Continue`
- 지금까지의 상태가 괜찮고, 클라이언트가 계속해서 요청하거나 요청을 완료한 경우엔 무시해도 된다.

`101 Switching Protocol`
- 클라이언트가 보낸 Upgrade 요청 헤더에 대한 응답으로 들어가며, 서버에서 프로토콜을 변경할 것이다.

`102 Processing`
- 서버가 요청을 수신하였으며, 처리중이지만 제대로 된 응답을 줄 수 없다.

`103 Early Hints`
- 주로 Link 헤더와 함께 사용되며 서버가 응답을 준비하는 동안 사용자 에이전트가 사전로딩을 할 수 있게 한다.

---

### 성공응답

`200 OK`
- GET: 리소스를 불러와서 메세지 바디에 전송되었음.
- HEAD: 개체 헤더가 메세지 바디에 있다.
- PUT / POST: 수행결과에 대한 리소스가 메세지 바디에 전송되었음.
- TRACE: 메세지 바디는 서버에서 수신한 요청 메세지를 포함한다.

`201 Created`
- 요청이 성공적이었고, 그 결과 새로운 리소스가 생성되었다.

`202 Accepted`
- 요청을 수신했지만 그에 걸맞는 행동을 할 수 없다.

`203 Non-Authoriative Information`
- 돌려받은 메타 정보 세트가 오리진 서버와 일치하지 않다.

`204 No Content`
- 요청에 대해 보내줄 수 있는 컨텐츠가 없다.

`205 Reset Content`
- 문서 뷰를 리셋해라.

`206 Partial Content`
- 클라이언트에서 복수의 스트림을 분할 다운로드 해라.

`207 Multi-Status`
- 여러 리소스가 여러 상태 코드인 상황이 적절한 경우에 해당되는 정보를 전달한다.

`208 Multi-Status`
- DAV에서 사용되며, 동일 컬렉션으로 바인드된 복수의 내부 멤버를 반복적으로 열거하는 것을 피해라.

`226 IM Used`
- 서버가 GET 요청에 대한 의무를 다 했다.

---

### 리다이렉션 메세지

`300 Multiple Choice`
- 요청에 대해 하나 이상의 응답이 가능하다.

`301 Moved Permanently`
- 요청한 리소스의 URI가 변경되었다.

`302 Found`
- 요청한 리소스의 URI가 일시적으로 변경되었다.

`303 See Other`
- 클라이언트가 요청한 리소스를 다른 URI에서 GET 방식으로 얻어야 할 때 서버가 클라이언트로 직접 보내는 응답.

`304 Not Modified`
- 클라이언트에게 응답이 수정되지 않았다는 것을 알려준다.

`305 Use Proxy`
- 요청한 응답은 반드시 프록시를 통해서 접속해야 한다.

`307 Temporary Redirect`
- 클라이언트가 요청한 리소스가 다른 URI에 있다.

`308 Permanent Redirect`
- HTTP 응답 헤더의 `Location:` 과 다른 URI에 위치하고 있다.

---

### 클라이언트 에러 응답

`400 Bad Request`
- 잘못된 문법으로 서버가 요청을 이해할 수 없다.

`401 Unauthorized`
- 클라이언트는 응답을 받기 위해 반드시 스스로를 인증해라.
- 401을 포함한 리스폰스를 되돌리는 경우에는 리퀘스트 된 리소스에 적용되는 challenge를 포함한 WWW-Authenticate 헤더 필드를 포함할 필요가 있다. 
- 브라우저가 처음 401 리스폰ㅅ를 받은 경우에는 인증을 위한 다이얼로그가 표시된다.

`403 Forbidden`
- 클라이언트는 컨텐츠에 접근할 권리를 가지고 있지 않다.

`404 Not Found`
- 서버는 요청받은 리소스를 찾을 수 없다.

`405 Method Not Allowed`
- 요청한 메소드는 서버에서 알고는 있지만 제거되었거나 사용할 수 없다.

`406 Not Acceptable`
- 서버가 사용자 에이전트에서 정해준 규격에 따른 어떠한 컨텐츠도 찾지 않았다.

`407 Proxy Authentication Required`
- 프록시에 의해 완료된 인증이 필요하다.

`408 Request Timeout`
- 요청한지 시간이 오래되었다.

`409 Conflict`
- 요청이 현재 서버 상태와 충돌되었다.

`410 Gone`
- 클라이언트가 요청한 컨텐츠가 서버에서 영구적으로 삭제되었다.

`411 Length Required`
- 서버에서 필요로 하는 Content-Length 헤더가 정의되지 않았다.

`412 Precondition Failed`
- 클라이언트 헤더에 있는 전제조건이 서버의 조건과 적절하지 않다.

`413 Payload Too Large`
- 요청한 엔티티가 서버에서 정의한 한계보다 크다.

`414 URI Too Long`
- 클라이언트가 요청한 URI의 길이가 너무 길다.

`415 Unsupported Media Type`
- 요청한 미디어 포맷을 서버는 지원하지 않는다.

`416 Requested Range Not Satisfiable`
- Range 헤더 필드에 요청한 범위를 만족시킬 수 없다.

`417 Expectation Failed`
- Except 헤더로 요청한 예상이 서버에서는 적당하지 않다.

`418 I'm a teapot`
- 커피를 찻 주전자에 끓이기를 거절한다... ?

`421 Misdirected Request`
- 서버로 유도된 요청은 응답을 생성할 수 없다.

`422 Unprocessable Entity`
- 문법오류로 따를 수 없다.

`423 Locked`
- 리소스 접근이 잠겨있다.

`424 Failed Dependency`
- 이전 요청이 실패해서 지금도 실패했다.

`426 Upgrade Required`
- 지금 사용된 프로토콜로 요청을 처리하는 것을 거절한다.

`428 Precondition Required`
- 업데이트 상실을 예방하여 충돌을 피하자.

`429 Too Many Requests`
- 지정된 시간에 너무 많은 요청이 들어왔다.

`431 Request Header Fields Too Large`
- 요청 헤더가 너무 크다.

`451 Unavailable For Legal Reasons`
- 불법적인 리소스로 요청이 들어왔다.

---

### 서버 에러 응답

`500 Internal Server Error`
- 서버가 처리하는 방법을 모르는 상황이다.

`501 Not Implemented`
- 서버에서 지원되지 않은 요청이다.

`502 Bad Gateway`
- 잘못된 응답이 수신되었다.

`503 Service Unavailable`
- 서버가 요청을 처리할 준비가 되지 않았다.
- 보통 서버가 과부하 상태이거나 점검중일 때 리스폰스에 포함시킨다.

`504 Gateway Timeout`
- 적시에 응답을 받을 수 없다.

`505 HTTP Version Not Supported`
- 요청에 사용된 HTTP 버전은 서버에서 지원되지 않는다.

`506 Variant Also Negotiates`
- 서버 내부 구성에 오류가 있다. 순환참조로 컨텐츠 협상이 이루어질 것이다.

`507 Insufficient Storage`
- 서버 내부 구성에 오류가 있다. 협상 프로세스의 적절한 종료지점이 아니다.

`508 Loop Detected`
- 무한루프를 감지했다.

`510 Not Extended`
- 요청에 대한 추가 확장이 필요하다.

`511 Network Authentication Required`
- 네트워크 액세스를 얻기 위해 클라이언트가 인증을 받아야 한다.