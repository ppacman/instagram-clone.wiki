# 인스타그램 클론코딩

# 주요 기능 소개 

## 회원가입 : /signUp

![image](https://github.com/ppacman/instagram-clone/assets/112596811/0dc4e88a-1cab-4bd6-9788-03dd09e067d6)
### 유효성 검사
프론트 자체적으로 정규식과, onChange 이벤트를 통한 유효성 검사,   통과 시 UI적으로 O,X 실시간 렌더링 및 버튼 활성화<br /> 
submit 시 서버에 회원 정보 저장 <br/>
회원가입 성공 시 바로 로그인 화면으로 이동
***
## 로그인 : /login 
![image](https://github.com/ppacman/instagram-clone/assets/112596811/f1d6f89d-fc2c-4123-a42c-fa95b053b4cb)

계정이 없을 시 회원가입 화면으로 이동하는 버튼 기능 <br />
onChange 이벤트로 사용자가 input에 입력한 값을 백엔드의 회원정보와 대조해, 일치하는지 검사 <br />
회원정보와 일치한다면 로그인 성공 <br />

***

## 메인 페이지 : /
![image](https://github.com/ppacman/instagram-clone/assets/112596811/a8902da7-9a1f-4af4-92e0-3a4633265e54)

유저들이 등록한 게시물들을 뿌려주는 mainPage (현재 백에 아무런 데이터가 없어서 빈 화면) <br />
### 사이드 바 : next에서 자체적으로 제공하는 layOut이라는 기능을 사용하여 어느 페이지로 이동해도 상시 존재하는 header,footer, sideBar와 같은 기능 구현 가능
마찬가지로 자체적으로 제공하는 "layOut 예외" 기능을 사용하여 로그인이나 회원가입같이 특정 페이지에는 sideBar를 렌더링 하지 않았음
사이드바 에서 메뉴를 클릭하면 해당 페이지로 이동하면서, 해당 아이콘이 활성화 됌 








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
