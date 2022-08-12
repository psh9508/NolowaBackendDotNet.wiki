# Direct Message
##  순서도

![Alt Text](https://user-images.githubusercontent.com/32666657/184266336-0933d71e-2463-42d5-8e93-7b11bd800483.png)

<br>

## Nuget Packages
|`NAME`|`REASON FOR USE`|
|:---:|:----:
|SignalR|소켓을 사용한 실시간 통신을 하기 위해서|
|Redis|실시간 통신의 응답성을 향상시켜 주기 위해서|
|Entity Framework CORE|ORM|

<br>

## 설명
1. Client가 로그인을 성공하고 서비스를 이용할 준비를 마쳤다.

2. 서버는 사용자의 ID와 Connection ID를 {key:value} 형태로 `Connection Manager`에 저장해둔다. <sup>[1](#1)</sup>

3. Client에서 chat창을 연다.

4. HTTP 통신으로 기존에 했던 대화를 가져온다.

5. Client에서 Direct Message를 다른 Client에게 보낸다.

6. 소켓을 통해 메시지 정보가 `DirectMessageHub`에 보내지면 메시지를 파씽하고 비동기적으로 `Redis`에 저장한다. `Redis`에서 저장하는 동시에 `2번`에서 저장한 `Connection Manager`를 이용해 받는 사람의 Connection ID를 가져와 상대 Client에게 메시지를 보낸다. <sup>[2](#2)</sup>

#

### 각주
<a name="1">1</a>: `SignalR`은 각 Client마다 자신의 Connection Id를 갖고 Application은 Client를 User의 `DB` Primarykey로 구분하기 때문에 둘의 연결관계를 만들어 줘야 `SignalR`입장에서는 들어온 메시지에 들어있는 Id를 이용해 올바른 Client에게 응답을 전달할 수 있다.

<a name="1">2</a>: `Redis`에 저장 된 데이터는 [`Channel<T>`](https://docs.microsoft.com/ko-kr/dotnet/api/system.threading.channels.channel-1?view=net-6.0)을 이용한 `pub/sub`구조로 된 설계로 비동기적으로 `DB`에 영구 저장된다.