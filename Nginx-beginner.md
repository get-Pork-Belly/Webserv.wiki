# nginx config



## 0. config 파일 분석하기 전에....

1. `nginx` 설치하기

   - `brew install nginx`

2. `nginx config` 파일 위치

   - `find / -name nginx.conf 2>/dev/null `
   - `brew` 로 설치 했기 때문에 `cd ~/.brew/` 폴더에서 검색하면 쉽게 찾을 수 있다.

   - `nginx.conf` 와 `nginx.conf.default` 두 개가 있다. 실제 적용되는 파일은 `nginx.conf`

3. `Index.html` 파일 위치
   - `~/.brew/var/www` 폴더에 위치한다.



-----

## 1. Config 파일의 구조

> `nginx config` 는 지시어(**<u>*directives*</u>**)에 의해 구성된다.

#### a. `simple directives`

- `name` 과 `parameters` 로 구성 된다.
  - `name` 과 `parameters` 는 `스페이스`로 구분되고 `;` 으로 끝난다. 

#### b. `block directives`

- `name` 과 괄호(`{, }`) 로 구성 된다.
- 괄호 안에는 다른 지시어들이 포함 될 수 있다.
  - 괄호 안에 다른 `Directives` 를 포함할 수 있는 지시어들을 `context` 라고 칭한다.
    - `events, http, server and location` 등이 `context` 의 예시다.

#### C. `Context`

- `Block directives` 이면서 다른 `Directives` 를 괄호 안에 포함할 수 있으면 `context` 라고 칭한다.

- `Context` 밖에 존재 하는 `Directives` 는 `main context` 라고 한다.

  - `events` 와 `http` 는 `main context` 

    - `server` 는 `http` 에 블록 안에 위치

    - `location` 은 `server` 블록 안에 위치한다. 정리하면 아래와 같다.

    - ```
      # http와 event는 main context다.
      
      http {
      	# 일반적으로 server 블록은 여러 개가 존재한다.
      		# 이 부분을 잘 짚고 넘어가자.
      	server {
      		location / {
      		
      		}
      	}
      }
      
      event {
      }
      ```

      

-----

## 2. Serving Static Content

> 웹 서버의 중요한 역할 중 하나는 `File` 을 전송하는 것이다.

- 웹 서버는 클라이언트로부터 요청 받은 파일을 (웹 서버의) 로컬 폴더에서 클라이언트에게 전송(Serve) 해줘야한다.
- 파일들이 위치하는 로컬 폴더의 위치를 설정 파일에서 지정해 줘야 한다.

```
location / {
	root   html;
		index  index.html index.htm;
}
location /test{
	root /Users/sanam/.brew;
}
```

- 위처럼 `location` 이 설정 되어 있을 때 `http://localhost:8080/test/test.img` 로 접속해보자.
  - `URI` = `host(localhost:8080)` + `path(/test/test.img)`
  - `location` 에서 `/test` 라는 `path` 가 오면 `root` 폴더가 `/User/sanam/.brew` 가 된다. 따라서 `~/.brew`에서 `test` 폴더를 찾고 폴더 안에 존재하는 `test.img` 를 가져온다. 



-----

## 3. Proxy Server

> 프록시 서버는 ***중계의 역할을 한다!***

- 클라이언트와 실제 서버의 가운데에 위치해서 클라이언트가 요청을 보내면 프록시 서버가 받은 요청을 진짜 서버로 보낸다. 그러면 진짜 서버는 요청을 처리하고 응답을 프롤시 서버로 보내면 프록시 서버가 받은 응답을 클라이언트한테 보내준다.
  - 초기의 목적은 스피드의 향상이었다. 현재는 다른 목적으로 많이 사용됨.



-----

### 참고 사이트

- [Beginner's Guide](http://nginx.org/en/docs/beginners_guide.html)
- [nginx configuration example](https://www.nginx.com/resources/wiki/start/topics/examples/full/)
- [Blog](https://12bme.tistory.com/366)
- [Blog2 추천](https://gonna-be.tistory.com/20)