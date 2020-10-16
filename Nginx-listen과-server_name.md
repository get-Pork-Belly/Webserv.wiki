## nginx port와 host

- nginx의 설정파일에서 `port`을 관리하는 지시어는 `listen` 이고, `host`를 관리하는 지시어는 `server_name` 입니다.

- 두 서버가 있다고 가정하겠습니다.
  - 두 서버의 `listen`과 `server_name`은 동일 할 수 있습니다.
  - 만약 두 서버의 `listen`이 같으면
    - 각각의 `server_name`은 달라야 합니다.
  - 두 서버의 `server_name`이 같으면
    - 각각의 `listen`이 달라야 합니다.
  - 즉, `listen`을 중복으로 사용하기 위해서는 `server_name`을 다르게 입력해야 하고
  - `server_name`을 중복으로 사용하기 위해서는 `listen`을 다르게 해야합니다.

- 설정파일이 이렇게 동작하는 이유는 
  - `server_name`과 `listen`은 결국 하나로 합쳐지고 이 합쳐진 문자열은 중복없이 유일해야하기 때문입니다.

- 따라서 아래와 같은 설정파일이 있다고 했을 때 이 설정 파일은 유효합니다.
```
http {
    server {
       listen       8080;
       server_name example.com
       location / {
           root /Users/sanam/.brew/var/;
           autoindex on;
       }
           client_max_body_size 10;
    }
    server {
       listen       8080;
       server_name abcd.com;

       location /test {
           root /Users/sanam/.brew/;
           autoindex on;
       }
    }
}
```

- 방금 우리는 여러 개의 서버가 동일한 포트를 가져도 `host`가 다르면 실행이 됨을 확인했습니다. 하지만 동일한 listen을 갖는 서로 다른 설정파일로 nginx를 실행시키면 실행이 실패합니다. 아까 분명 `port`가 같아도 `host`가 다르면 된다고 했었는데 여기서는 왜 안될까요?
  - 답은 간단합니다. 인터넷 통신을 하는 프로세스는 하나 이상의 포트를 갖지만, 각 프로세스의 포트는 중복되지 못합니다.
  - 즉, 80 포트를 갖는 nginx(pid: 3220)를 하나 실행시키면 포트 80은 프로세스 3220에 종속되고 다른 프로세스가 사용하지 못하게 되는 겁니다. 