<details><summary>2020. 10. 13.</summary><blockquote>

init_servers

서버제너레이터생성자(서버매니저 자기자신을 넣음)

기존 -> convertFileToString(config_file_path) -> convertFileToStringVector (설정 파일이 들어오면 한줄한줄을 스트링으로 만들고 벡터화시킴)
- 명세서에도 반영되어있음.

-> config_file_path 를 const char *로 변경

-> 생성자에서도 조금 바뀜. 생성자: 초기화시 스트링 변환 없이 config_path만 넣ㅇ어줌

isValidConfigFile은 아직 하지 않았음.

setGlobalConfig 는 아직 미완 (맵으로 바꾸는게 나을 것 같음) -> parseHttpBlock()으로 변경하는 게 나을 듯 . _http_config 변수 필요!

generateServers(this->_servers) parameter: 서버벡터의 포인터

server_config를 맵으로 만들었음.

서버의 생성자는 서버컨피그 맵을 넣어줌

TODO는 이슈가 생길 수 있는 부분 (주의깊게 보기)
</blockquote></details>

<details><summary>2020. 10. 08.</summary><blockquote>

- 문제) timeout에 적정한 값은? 
- 해결) 

- 문제) 매크로함수도 직접 구현해야하는가?
- 해결) 직접 구현해야한다.


</blockquote></details>
<details><summary>2020. 10. 06.</summary><blockquote>

- 프로젝트 관리방법을 협의함.
- 팀원 모두 RFC 분석작업 시작. 


</blockquote></details>


<details><summary>2020. 10. 05.</summary><blockquote>

본격적으로 프로젝트를 시작하기에 앞서 subject를 함께 분석함.
분석한 것을 토대로 학습해야할 내용을 정리하였고, 기본적인 github Projects 사용방법을 협의함.
  
sanam
- 헤더정리

yohlee
- 상태값 정리

iwoo
- 소켓프로그래밍 공부

공통
- http
- 소켓프로그래밍
  - select
- 이후 rfc 공부 정리
  - cgi, config, 요청방법 등...
  
이후 설계하기.

</blockquote></details>

