#### 문제점 발생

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

