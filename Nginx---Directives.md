# Directives



## 1. `http`

> 실제 nginx에서도 하나만 사용하는 것을 권장한다. 생략되어도 되지만 통일성을 위해서 `ft_nginx`에서는 반드시 하나를 선언하자.

#### a. `http`  블록은 반드시 하나만 선언한다.

- `http` 블록이 없거나 두 개 이상이면 서버 실행 자체를 실패한다.



---

## 2. `server`

> 하나의 `server` 블록은 하나의 `가상호스트` 를 생성한다.

#### a. 포함되는 `Directives`

- `listen`

  - 요청이 들어오는 `port` 번호. 디폴트 값은 `8080` 이다.

- `server_name`: `curl` 명령어를 이용해서 요청을 보낼 때 사용할 수 있다. 보통의 경우에는`DNS` 이름으로 사용하는 듯.

  - 이 지시어도 디폴트를 설정해야 하는지 알아보자.

- `location`-> 평가 항목의 `multiple route` 와 관련이 있다.

  - `block` 지시어다.

  - `static file` 이 저장되어 있는 위치.

  - `URI` 관련 된 부분이다. 꼼꼼하기 살펴보자.

  - `http://localhost:8080/test/test.img` 라는 요청이 들어오고, `location /test` 라는 블록이 있다고 하자. 이 경우에 `url` 의 `path` 에 있는 `test` 가 `location /test` 와 같기 때문에 `location` 블록 안에 있는 `root` 위치에서 `static file` 을 찾고 클라이언트에게 전송해 준다.

    - ```shell
      location /test{
      	root /Users/sanam/.brew;
      }
      ```

- `root`

  - 기본 루트를 설정한다. 
  - `Default` 값을 설정해주자.
  - `http`, `server`, `location` 등에 들어올 수 있다.
    - 블록 안으로 들어갈 수록 `specificate(구체화)` 된다. 즉 `root`가` http`  에도 ,`server` 에도 있다면 `server` 블록 안에 있는 `root` 를 선택한다.

#### b. `server` 블록은 반드시 하나 이상으로 선언한다.

- `Server` 블록이 하나도 없다면 서버 실행 실패.
- 만약 하나 이상이라면 선언된 블록 수 만큼 `서버` 를 생성한다.

#### c. `첫 번째 서버` 블록이 `Default` 블록이 된다. - 이 부분은 학습이 더 필요하다.

- `디폴트 서버` 라는 것은 모든 다른 서버에 유효하지 않는 요청이 들어온다면 이런 모든 요청에 대한 응답을 `Default server` 가 해야한다는 것이다.
  - 그런데 틀린 주소로 요청이 오면 당연히 오류가 발생해야하는거 아닌가...?

#### d. `listen` 은 생략 될 수 있다. 중복이 있다면 서버 실행 자체가 불가능.

- `Default`: 8080

- `Maximun`: 65535 (2\*\*16 - 1)
- 만약 `Well-Known` 포트를 사용하기 위해서는 소켓의 옵션을 설정해줘야 한다.(코드 부분)
  - `setsockopt` 함수의 인자로 `reuse~~` 를 넣어주자.

#### E. `location` 은 라우트 주소다. 서버 당 하나 이상이 입력 되어야 한다.

- 만약 `location` 블록에 root가 없다면 상위 블록에서 선언된 `root` 를 사용하자. 그래도 없다면 `디폴트 루트`를 사용하자.

- 선택된 `root` + `/route_path` 가 파일의 위치가 된다.



#### F. `index.html` 과 `autoindex on`

- 만약 라우트 된 위치에 `index.html` 이라는 파일이 있다면 반드시 `index.html` 파일을 띄운다.
- `autoindex on` 이고 `request URI` 가 `특정 파일` 이 아니라 `폴더` 라면 `파일 목록` 이 뜬다.





