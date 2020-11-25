CGI에게 Data를 보낼 때 usleep을 해주지 않으면 client가 완전한 응답을 받을 수 없는 문제가 있었다.

이 곳에서 무조건 usleep의 적정값을 찾아야 하는 것인지에 대한 고민도 있었다. 하지만 크기가 큰 payload를 처리해야 할 때 usleep의 고정시간 지연은 병목으로 다가왔다.

usleep을 사용하지 않고 해결할 수 있는 방법이 있을까? select를 거치는데 왜 usleep을 써야 하는거지?

---

usleep이 필요했던 기존 코드에서는 크게 두 가지 문제가 있었다.
- 첫 번째 문제: `write_fd_to_cgi`가 select를 거치지 않고 있었다.
- 두 번째 문제: pipe의 I/O stream이 채워지고 비워지는 시간을 보장하지 않고 있었다.

---

위 두 가지 문제를 이해하기 위해서는 기존 코드의 작동방식을 되짚어볼 필요가 있다.

CGI를 처리하던 기존 프로세스
```
1. forkAndExecute 함수 실행
2. write_fd_to_cgi -> WRITE set
3. sendDataToCGI
  write 성공 시 read_fd_from_cgi READ set & client_fd READ clear
4. readDataFromCGI
  read 성공 시 read_fd_from_cgi READ clear & client_fd WRITE set
5. sendResponse
  write 성공 시 client_fd WRITE clear & read_fd_from_cgi READ set
6. sendDataToCGI
7. readDataFromCGI
8. sendResponse
...
```

우리의 서버는 write_fd_to_cgi 를 select에 거치게 하지 않고 계속 WRITE 플래그가 set 되어 있는 상태로 방치했었다.

하지만 5번에서 어떻게 6번으로, 우리가 계획했던 순서대로 진행될 수 있었는가?
- 그 이유는 항상 write_fd_to_cgi의 fd값이 client_fd와 read_fd_from_cgi 값 사이에 존재했기 때문에 문제없이 위의 순서대로 실행되고 있었던 것이다.

만약 write_fd_to_cgi가 어떠한 이유로 client_fd보다 낮은 값으로 열려있게 된다면 분명히 select error 혹은 write Error 가 나타났을 것이다.

따라서 write_fd_to_cgi 역시 select를 거쳐야 한다는 것까진 이해가 되었다.

그렇다면 어째서 usleep이 필요했던 것일까? 그것도 다른 곳은 아닌 sendDataToCGI 함수를 시작할 때만 필요했던 이유.

그것은 바로 
pipe의 입출력 스트림은 (출구만 다를 뿐) 서로 연결되어 있는데, 공유하는 버퍼가 온전히 비워질 수 있는 시간을 보장하지 않은 채 그 버퍼를 다시 채워주려고 했기 때문이었다.

---

예를 들어보자.

- client fd: 8
- write_fd_to_cgi: 21
- read_fd_from_cgi: 22

위의 fd 값들을 각각 가지고 있다고 했을 때, 

```
1. forkAndExecute 함수 실행
  -> 8번  fd: read 1 write 0
  -> 21번 fd: read 0 write 0
  -> 22번 fd: read 0 write 0

2. write_fd_to_cgi -> WRITE set
  -> 8번  fd: read 1 write 0
  -> 21번 fd: read 0 write 1
  -> 22번 fd: read 0 write 0

3. sendDataToCGI
  write 성공 시 read_fd_from_cgi READ set & client_fd READ clear
  -> 8번  fd: read 0 write 0
  -> 21번 fd: read 0 write 1
  -> 22번 fd: read 1 write 0

4. readDataFromCGI
  read 성공 시 read_fd_from_cgi READ clear & client_fd WRITE set
  -> 8번  fd: read 0 write 1 < sendResponse 하고나서 
  -> 21번 fd: read 0 write 1 < 해당 select 순회 때 바로 sendDataToCGI로 먼저 들어감.
  -> 22번 fd: read 0 write 0

5. sendResponse
  write 성공 시 client_fd WRITE clear & read_fd_from_cgi READ set
  -> 8번  fd: read 0 write 0
  -> 21번 fd: read 0 write 1
  -> 22번 fd: read 1 write 0

6. sendDataToCGI
7. readDataFromCGI
8. sendResponse
...
```

위와 같은 상태로 진행된다.

주목해야 할 것은 바로 4번 프로세스.
write_fd_to_cgi 는 계속 WRITE셋이 올라가 있기 때문에 client_fd가 WRITE일 때
sendResponse를 끝마치고 나서 곧장 sendDataToCGI 함수로 들어가게 된다.

이것이 바로 usleep이 필요했던 이유였다.

이 짧은 시간동안, receiveDataFromCGI 함수에서 채워진 read_fd_from_cgi 파이프의 입출력스트림이 비워지기 전에

반대쪽 출구에서 같은 입출력스트림에 write_fd_to_cgi 파이프가 데이터를 write해버리는 상황이 발생하게 되는 것이다.

파이프에서는 입출력스트림이 연결되어 있다는 것, 즉 한 스트림을 공유하고 있기 때문에 버퍼가 비워지는 시간을 보장하지 않았어서 문제가 생기는 것이었다...

---

따라서 write_fd_from_cgi 역시 셀렉트를 거치게 변경하였다.
```
1. forkAndExecute 함수 실행
  -> 8번  fd: read 1 write 0
  -> 21번 fd: read 0 write 0
  -> 22번 fd: read 0 write 0

2. write_fd_to_cgi -> WRITE set
  -> 8번  fd: read 1 write 0
  -> 21번 fd: read 0 write 1
  -> 22번 fd: read 0 write 0

3. sendDataToCGI
  write 성공 시 read_fd_from_cgi READ set & client_fd READ clear & write_fd_to_cgi WRITE clear
  -> 8번  fd: read 0 write 0
  -> 21번 fd: read 0 write 0
  -> 22번 fd: read 1 write 0

4. readDataFromCGI
  read 성공 시 read_fd_from_cgi READ clear & client_fd WRITE set
  -> 8번  fd: read 0 write 1
  -> 21번 fd: read 0 write 0
  -> 22번 fd: read 0 write 0

5. sendResponse
  write 성공 시 client_fd WRITE clear & write_fd_to_cgi WRITE set
  -> 8번  fd: read 0 write 0
  -> 21번 fd: read 0 write 1
  -> 22번 fd: read 0 write 0

6. sendDataToCGI
7. readDataFromCGI
8. sendResponse
...
```

위처럼 pipe fd와 client fd의 READ/WRITE 들을 청기백기 하듯이 가지고 놀아주면 해결된다.

이렇게 select로 변경사항들을 감지해주면, usleep 없이 버퍼가 비워지고 채워지는 시간들을 보장할 수 있게 된다.

문제 해결!

끝.