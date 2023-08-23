# 인스타그램 클론코딩
## 구현해야 하는 주요 기능 
### 로그인
* 회원가입( 유효성 검사)
* 로그인
* 소셜 로그인 구현
* 비밀번호 찾기

### 메인페이지 
* 스토리
* header
* footer
* 게시물 좋아요, 댓글, 


### 탐색 탭

### 릴스

### DM

### 알림

### 게시물 등록

### 자신 프로필

***

### 탐색 : /search

1. ui
<img width="1512" alt="Screenshot 2023-08-23 at 10 22 37 PM" src="https://github.com/ppacman/instagram-clone/assets/73984822/cc6480c6-dbdc-4c30-974a-81fb66e62255">

2. input값 입력시 ui  
    - input 값이 입력될때마다 onChange 이벤트를 이용하여 검색값 렌더링
<img width="1512" alt="Screenshot 2023-08-23 at 10 22 48 PM" src="https://github.com/ppacman/instagram-clone/assets/73984822/94960f9b-3d9a-4ad5-9ddd-b64e5dc0a094">


### 채팅 : /chat

1. ui 
    - 1대1 디엠기능은 미구현
    - 다대다 채팅기능 구현완료

<img width="1512" alt="Screenshot 2023-08-23 at 10 36 47 PM" src="https://github.com/ppacman/instagram-clone/assets/73984822/25612527-c53c-4d26-89b4-602ce7fd3278">

2. 채팅방 ui

![image](https://github.com/ppacman/instagram-clone/assets/73984822/0c8fc3ab-6ac0-4f84-8f7e-cde36a60da84)

- 코드 
1. 채팅방 입장시에 socket을 생성한다.
2. onopen : 소켓이 생성되면 호출되는 함수, 입장메세지를 보내 사용자들에게 전달
3. onmessage : 서버에서 받아온 메세지를 처리
4. onclose : 소켓이 연결 종료가 되면 호출되는 함수
5. sendMessage : 사용자가 작성한 메세지를 websocket을 통해 전달
```javascript
useEffect(() => {
    const socketInstance = new SockJS("http://localhost:8080/ws/chat");
    setSocket(socketInstance);

    socketInstance.onopen = () => {
      setConnectedSocket(true);
      socketInstance.send(JSON.stringify({ type: "join", roomId, userName }));
    };

    socketInstance.onmessage = (event: MessageEvent) => {
      const receivedMessage = JSON.parse(event.data);
      setMessages((prevMessages) => [...prevMessages, receivedMessage]);
    };

    socketInstance.onclose = () => {
      setConnectedSocket(false);
    };

    return () => {
      if (socketInstance) {
        socketInstance.close();
      }
    };
  }, [roomId]);

function sendMessage() {
    if (socket && socket.readyState === SockJS.OPEN) {
      // const messageToSend = `${username}: ${message}`;
      socket.send(
        JSON.stringify({ type: "message", roomId, userName, message })
      );
      setMessage("");
    }
  }

```
