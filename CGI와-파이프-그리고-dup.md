#### 메인프로세스와 CGI프로세스 데이터 주고받기

> `pipe[0]`은 파이프의 출구, `pipe[1]`은 파이프의 입구.
>
> > 파이프의 입구로 데이터를 `write` 하면 파이프의 출구에서 `read` 할 수 있다.
> >
> > 자식프로세스에서 파이프의 입구에 `write`를 하면 부모프로세스에서 파이프의 출구로 부터 `read` 하면 프로세스 간 통신이 된 것이다.

- 인터넷에 있는 대부분의 예제를 보면 `dup` 을 사용하지 않고 `pipe_fd` 만을 이용해서 데이터를 읽고, 쓴다. 하지만 우리는 `execve` 를 이용해서 `CGI` 프로그램을 실행시킨다. `CGI프로그램`을 실행시키면 `자식`이 아닌 `CGI 프로세스`가 된다.

- `CGI` 프로그램은 우리가 직접 만든 것일 수도 있지만, 누군가가 만들어 놓은 프로그램일수도 있다. 따라서 위의 경우처럼 단순히 `파이프에서 데이터를 읽어오자! `와 같은 방법은 통하지 않는다. 

- 다행히도 `CGI 프로그램` 이 정상적인 `CGI`가 되기 위해서는 지켜야 할 규칙이 있다. 바로 `STDIN`과 `STDOUT`으로 데이터를 전송하고 받아야 한다는 것이다. 

- 따라서 우리(메인 프로세스)는 `자식 프로세스`가 `CGI 프로세스` 가 되기 전(`execve` 함수 호출 전)에 어떤 `특수한 방법`을 이용해서 `CGI 프로세스`  의 `STDIN`과 `STDOUT`을 `pipe`와 연결 시켜야 한다. 

- 그렇다면 `특수한 방법` 이란 무엇인가? 바로 `dup2`다.

  - ```c++
    /*
    ** oldfd: 실세
    ** newfd: 꼭두각시
    */
    int dup2(int oldfd, int newfd)
    ```

  - 우리가 사용할 `FD`는 `newfd`다.  하지만 영향을 받는 쪽은 `oldfd`가 된다.

  - `newfd`는 근혜, `oldfd`는 순실 이라고 생각하자.

    ```c++
    입금(newfd(근혜), money, 박카스 한 박스)
    ```

  - 위처럼 사용하면 우리는 `newfd 근혜`에다가 `돈` 를 입금한 것처럼 보이지만,  실제로는 `oldfd 순실`이 돈을 가져간다.

  - 즉 `newfd`는 `oldfd` 의 ***꼭두각시***!

- 이제 `dup2` 을 이용해서 `CGI 프로세스` 의 `STDIN` 과 `STDOUT`을 `pipe`의 꼭두각시로 만드는 예시를 보자.

```c++
int pipe_fd[2];
int pid;
pipe(pipe_fd);	// 파이프를 만들어 두자. pipe[0]은 파이프의 출구 pipe[1]은 파이프의 입구. write는 pipe[1]로 하고 read는 pipe[0]에서 하면 된다.
pid = fork();	// 자식 프로세스가 생김. 
if (pid == 0)	// 자식 프로세스 == CGI 프로세스
{
    // execve를 하기전에 먼저 STDIN과 STDOUT을 pipe의 꼭두각시로 만들자.
    // 자식프로세스의 STDIN은 이제 pipe_fd[0] 이 된다.
    dup2(pipe_fd[0], STDIN_FILENO);
    // 자식프로세스의 STDOUT은 이제 pipe_fd[1] 이 된다.
    dup2(pipe_fd[1], STDOUT_FILENO);
    
    // 아래의 함수를 실행시키면 자식 프로세스는 이제 자식이 아닌 별개의 프로세스 CGI 프로세스가 된다.
    // 그리고 아래의 프로세스에서는 STDIN으로 데이터를 읽는다고 생각하지만 
    // 실제로는 부모가 파이프에 입력한 값을 pipe_fd[0]으로 읽게될 것이고
    // STDOUT으로 데이터를 출력하지만 실제로는 pipe_fd[1]을 통해 부모에게 전송이 된다.
    execve(cgi_path, argv, envp);
}
```

-----

#### 요약

- 정리하자면 `파이프` 라는 파일디스크립터 두 개를 만들면 부모와 자식간에 통신이 가능하게 된다.
- 하지만 `CGI 프로세스`는 처음에는 자식이었지만 `execve` 함수가 실행된 이후로는 `자식이 아닌 별개의 프로로세스가 된다`. 따라서 `pipe` 함수 하나만으로는 통신이 불가능하다.
- 이 때 사용하는게 바로 `dup`이다. `dup` 을 통해 자식이 `CGI 프로세스`로 변절하기 전에 미리 손을 써 놓는 것이다.
  - 이 방법이란 `CGI 프로세스` 의 `STDIN`, `STDOUT` 을 `pipe fd`의 꼭두각시로 만들어 버리는 것.
- 이렇게 되면 우리 서버에서는 CGI를 실행할 때 아래와 같은 순서를 따르게 될 것이다.
  1. 위에 정리된 방법을 통해서 `CGI 프로세스`의 `STDIN`과 `STDOUT`을 꼭두각시로 만든다.
  2. `execve` 된 `CGI 프로세스`는 `STDIN`으로 입력이 들어어기 전까지 `블록`상태에 빠져 있게 된다.
  3. 부모는 파이프의 입구(`pipe[1]`)로 데이터를 입력(`write`)한다.
  4. 파이프의 입구(`[pipe[1]`)로 입력(`write`)된 데이터는 파이프의 출구(`pipe[0]`)로 간다.
  5. 이전에 `pipe[0]` 의 꼭두각시로 `CGI 프로세스` 의 `STDIN`을 연결시켜놓았기 때문에 블록 상태에 빠져있던 `CGI 프로세스`는 데이터를 낚아채고(`read`) 좋아라 하고 자기 작업을 시작한다.
  6. `CGI 프로세스`는 작업이 끝나면 `STDOUT`으로 데이터를 출력(`write`)한다.
  7. `CGI 프로세스`의 `STDOUT`은 `pipe[1]`의 꼭두각시다. 즉 `CGI 프로세스` 의 출력은 파이프의 입구로 들어가게 된다.
  8. 자, 이제 대망 끝이다. 메인 프로세스는 파이프의 입구(`pipe[1]`)에서 데이터를 `read` 한다.  그러면 이제 끝이다...

---

#### 문제점 발생 - 파이프를 2 개 만들면 해결!

- 현재 코드에서는 `sleep`을 해주지 않으면 메인 프로세스에서 파이프를 통해 write 한 데이터를 `CGI 프로세스`가 가져가지 못하고 메인 프로세스가 그대로 읽어와 버리는 문제가 발생한다.
- 이 문제는 시간차이 문제 때문에 발생한다.
- 단순하게 `usleep`와 같은 함수만 사용해도 괜찮겠지만, 불완전한 방법이므로 다른 해결책 찾아야함.
- pipe를 2개 만들면 해결할 수 있다.
  - `CGI 프로세스`
    - `pipe1`의 출구(`pipe1[0]`)로부터 데이터를 `read` 
      - `pipe1[0]` 을 앞으로 `stdinOfCGI`
    - `pipe2`의 입구(`pipe2[1]`)로 데이터를 `write`
      - `pipe2[1]`을 앞으로 `stdoutOfCGI`
  - `메인 프로세스`
    - `pipe2`의 출구(`pipe2[0]`)로부터 데이터를 `read`
      - `pipe2[0]`을 앞으로 `readFdFromCGi`
    - `pipe1`의 입구(`pipe1[1]`)로 데이터를 `write`
      - `pipe1[1]`을 앞으로 `writeFdToCGI`

```c++
int pipe1[2];
int pipe2[2];

pipe(pipe1);
pipe(pipe2);

int stdinOfCGI = pipe1[0];
int stdoutOfCGI = pipe2[1];

int readFdFromCGI = pipe2[0];
int writeFdToCGO = pipe1[1];

int pid;
pid = fork();

if (pid == 0)
{
    // 1. pipe1의 출구를 STDIN으로 만들자.
    dup2(stdinOfCGI, STDIN_FILENO);
    // 2. pipe2의 입구를 STDOUT으로 만들자.
    dup2(stdoutOfCGI, STDOUT_FILENO);
    
    execve(CGI);
}
...

```


### 어느 부분 어떻게 수정해야 할까?

1. `Response`

```c++
class Response
{
    ...
    /* Before
    int _pipe_in;
    int _pipe_out;
    */
    ... 
    /* After */
    int stdinOfCGI;		//pipe1[0];
    int stdoutOfCGI;	//pipe2[1];
   
    int readFdFromCGI;	//pipe2[0];
    int writeFdToCGI;		//pipe1[1];
      
    void setStdinOfCGI(int fd);
    void setStdOutOfCGI(int fd);
    void setReadFromCGI(int fd);
    void setWriteToCGO(int fd);
       
    int getStdinOfCGI(int fd);
    int getStdoutOfCGI(int fd);
    int getReadFdFromCGI(int fd);
    int getWriteFdToCGI(int fd);
};
```

   

2. `openCgiPipe` (`Server`의 메쏘드)

```c++
Server::openCgiPipe(int fd)
{
    Log::trace("> openCgiPipe");
    //NOTE 인자로 들어오는 fd는 client_fd다.
    Response& response = this->_responses[fd];

    int pipe1[2];
    int pipe2[2];
    //TODO: 예외객체
    if (pipe(pipe1) < 0)
        return ;
    if (pipe(pipe2) < 0)
        return ;
    int stdin_of_CGI = pipe1[0];
	int stdout_of_CGI = pipe2[1];

    int read_fd_from_CGI = pipe2[0];
    int write_fd_to_CGi = pipe1[1];
    //NOTE pipeFd[0] -> CGI가 데이터를 읽어올 곳.
    //NOTE pipeFd[1] -> 메인 프로세스가 데이터를 CGI에 넘겨줄 통로
    //NOTE CGi 작업이 끝나면, pipeFd[1]로 데이터를 읽어오자.

    response.setStdinOfCGI(stdinOfCGI);
    response.setStdoutOfCGI(stdoutOfCGI);
    response.setReadFdFromCGI(readFdFromCGI);
    response.setWriteFdToCGI(writeFdToCGI);
    //NOTE fcntl
    fcntl(stdin_of_CGI, F_SETFL, O_NONBLOCK);
    fcntl(stdout_Of_CGI, F_SETFL, O_NONBLOCK);
    fcntl(read_fd_from_CGI, F_SETFL, O_NONBLOCK);
    fcntl(write_fd_to_CGI, F_SETFL, O_NONBLOCK);

    // FdTable에 등록하는 FD는 메인프로세스에서 우리가 직접
    // read, wirte 할 두 개의 fd만 하면 된다.
    this->_server_manager->setCGIPipeOnFdTable(read_fd_from_CGI, fd);
    this->_server_manager->setCGIPipeOnFdTable(write_fd_to_CGI, fd);
    this->_server_manager->updateFdMax(read_fd_from_CGI);
    this->_server_manager->updateFdMax(write_fd_to_CGI);

    //NOTE writeFdToCGI에 write 플래그를 세워주자! 이 부분은 forkAndExecuteCGI에서 해주기로 한거 아닌가...?
    //this->_server_manager->fdSet(writeFdToCGI, FdSet::WRITE);
    Log::trace("< openCgiPipe");
}
```



3. `forkAndExecuteCGI`

```c++
void
Server::forkAndExecuteCgi(int fd)
{
    Log::trace("> forkAndExecuteCgi");
    // fd: CLIENT
    Response& response = this->_responses[fd];
    int stdin_cgi = response.getStdinOfCGI();
    int stdout_cig = response.getStdoutOfCGI();
    char **argv = this->makeCgiArgv(fd);
    char **envp = this->makeCgiEnvp(fd);
    pid_t pid;
    int ret;
   
    if ((pid = fork()) < 0)
        throw ("fork failed");
    else if (pid == 0)
    {
        if (dup2(stdin_cgi, STDIN_FILENO) < 0)
            throw ("dup2 STDIN error");
        if (dup2(stdout_cgi, STDOUT_FILENO) < 0)
            throw ("dup2 STDOUT error");
        if ((ret = execve(argv[0], argv, envp)) < 0)
        {
            std::cout << "argv[0]: " << argv[0] << std::endl;
            std::cout << "execve error" << std::endl;
            exit(ret);
        }
        exit(ret);
    }
    else
    {
           
        response.setCgiPid(pid);
        // this->_server_manager->fdClr(fd, FdSet::READ);
        ft::doubleFree(argv);
        ft::doubleFree(envp);
        //NOTE writeFdToCGI에 write 플래그를 세워주자!
      	this->_server_manager->fdSet(response.getWriteFdToCGi(), FdSet::WRITE);
    }
    Log::trace("< forkAndExecuteCgi");
}
```

   

4. `sendDataToCgi`

```c++
void
Server::sendDataToCgi(int write_fd_to_cgi)
{
    //NOTE: FD는 PIPE_OUT(파이프의 입구)
    //NOTE: FD는 writeFdToCGI
    Log::trace("> sendDataToCgi");

    int bytes = 0;
    int client_fd = this->_server_manager->getConnectedFd(fd);
    int content_length;
    int transfered;
    char* body;
    Request& request = this->_requests[client_fd];
    Response& response = this->_responses[client_fd];

    content_length = request.getContentLength();
    transfered = request.getTransfered();
    body = ft::strdup(request.getBodies());
    // 만약 transfered >= body.size 가 되는 상황이 발생할 수도 있지 않을까..?

    bytes = write(write_fd_to_cgi, &body[transfered], content_length);
    free(body);
    if (bytes > 0)
    {
        transfered += bytes;
        request.setTransfered(transfered);
        if (transfered == content_length)
            this->closeFdAndSetFd(write_fd_to_cgi, FdSet::WRITE, response.getReadFdFromCGI(), FdSet::READ);
    }
    else if (bytes == 0)
        throw "write error"; //error 500
    else
        throw "write error"; //error 500
	Log::trace("< sendDataToCgi");
}
```



5. `readDataFromCGI`

```c++
void
Server::receiveDataFromCgi(int read_fd_from_cgi)
{
    // fd: read_fd_from_cgi
    Log::trace("> receiveDataFromCgi");
    //usleep(30000); 이제 sleep이 없어도 된다.
    int status;
    int client_fd;
    int bytes;
    char buf[BUFFER_SIZE + 1];

    client_fd = this->_server_manager->getConnectedFd(read_fd_from_cgi);
    Response& response = this->_responses[client_fd];
    ft::memset(static_cast<void *>(buf), 0, BUFFER_SIZE + 1);

    // 메인프로세스는 CGI 프로세스에서 출력하는 값을 파이프의 출구(pipe[0]) 으로부터 읽는다.
    bytes = read(read_fd_from_cgi, buf, BUFFER_SIZE + 1);
    if (bytes > 0)
    {
        response.setBody(buf);
        this->closeFdAndSetFd(read_fd_from_cgi, FdSet::READ, client_fd, FdSet::WRITE);
        // wait을 하는 부분도 조금은 이상한듯싶다.
        waitpid(response.getCgiPid(), &status, 0);
    }
    else if (bytes == 0)
        std::cout << "read end!" << std::endl;
    else
    {
        throw("cgi read error");
    }
    Log::trace("< receiveDataFromCgi");
}
```

