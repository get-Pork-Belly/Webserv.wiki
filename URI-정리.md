# URI: Uniform Resource Identifiers 란 무엇인가?

RFC2396에 따르면
- Uniform: 통일된 서식을 결정하는 것 + 여러 종류의 리소스 지정 방법을 구별없이 취급할 수 있게 한다.
- Resource: 식별 가능한 모든 것으로 이미지 + 서비스 + 도큐먼트 파일 등을 포함한다.
- Identifiers: 리소스를 참조하는 오브젝트이며 식별자로 명명된다. 결국 스키마를 나타내는 리소스를 식별하기 위한 것임.

자 그렇다면 스키마란 무엇일까? 스키마는 리소스를 얻기 위한 수단에 이름을 붙이는 방법이다.
- HTTP의 경우에는 'http' 스키마를 사용하며 'ftp', 'mailto', 'telnet' 등이 있다.
- 공식스키마의 경우 [IANA](http://www.iana.org/assignments/ri-schemes) 를 참고하도록 하자.

URI는 리소스를 식별하기 위한 문자열 전반이다. URL은 네트워크 상의 리소스가 어떤 장소에 있는지를 나타내는 도구이기 때문에 URL은 URI의 서브셋이라고 할 수 있다.
### URI 예시
```
ftp::ftp.is.co.za/rfc/rfc1808.txt
http://www.left.org/rfc/rfc2396.txt
telnet://192.0.2.16:80/
```

그냥 이해하기 편하게 URI를 URL이라고 생각해도 된다고 한다..!

---

# URI 포맷

```
http://user:pass@www.example.jp:80/dir/index.htm?uid=1#ch1
- http:// 스키마 (data:, javascript: 와 같이 데이터 & 프로그램을 스키마로 지정할 수도 있다)
- user:pass 자격정보 (서버로부터 리소스를 취득하기 위한 옵션)
- www.example.jp 서버주소 (DNS 이름이나 192.0.0.1과 같은 IPv4 주소가 될 수 있음)
- :80 포트 (생략 시 디폴트 포트가 사용됨)
- dir/index.htm 계층적파일경로 (특정 리소스를 식별하기 위한 경로로 디렉토리 지정방식과 동일하다)
- uid=1 쿼리 (파일경로로 지정된 리소스에 던져주기 위한 파라미터 옵션)
- ch1 프래그먼트식별자 (리소스에서 서브 리소스를 가리키기 위한 옵션)
```
