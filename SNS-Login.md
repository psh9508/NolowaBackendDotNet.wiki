# SNS Login

## Summary
국제 표준 `OAuth`를 이용한 Social Media을 이용한 Login 기능이다. `OAuth`라는 국제 표준을 따르기 때문에 Google이나 카카오와 같은 서비스를 표준화된 `inetface`로 추상화 할 수 있고 공통 코드는 `acstract class`를 상속하는 구조를 설계하였다. `OAuth`를 구현하는 다른 Social Media의 로그인 기능을 구현해야 한다면 아래의 설계를 이용하고 몇가지 설정 정보만 추가하면 쉽게 구현이 가능하다. `AuthenticationService`에서는 다양한 Social Media Login 기능을 ISNSLogin 인터페이스로 추상화된 객체로만 소통하므로 [`OCP`](https://ko.wikipedia.org/wiki/%EA%B0%9C%EB%B0%A9-%ED%8F%90%EC%87%84_%EC%9B%90%EC%B9%99)에 맞는 설계가 된다.

<br>

<div align=center>    
    <img src="https://user-images.githubusercontent.com/32666657/185172090-324d7776-9318-4f9d-8503-9c27c715dc87.png" width=500>
</div>

<br>


### Interface
```csharp
public interface ISNSLogin
{
    // 설정 정보를 이용해 로그인 요청을 할 수 있는 URI를 조합해서 호출한다.
    string GetAuthorizationRequestURI();
    // 설정 정보를 이용해 사용자 로그인 허락에 따른 Redirect URI를 만들고 
    // Redirect URI에서 온 Access Token을 Http header에 설정한다.
    Task<bool> SetAccessTokenAsync(string code);
    // 설정된 Access Token을 이용해서 해당 Social Media에게 사용자의 정보를 얻는다.
    // 이 정보를 이용해 추후에 DB의 값과 비교해 로그인 기능을 수행한다.
    Task<TResponse> GetUserInfoAsync<TResponse>();
}
```

### Abstract Base Class
```csharp
public interface ISNSLogin
{
    public abstract class SNSLoginBase
    {
        // 이 클래스를 상속 받는 쪽에서는 아래의 3개의 정보를 설정해줘야한다.

        // 각 Social Media에 맞는 로그인 요청 Endpoint
        abstract protected string AuthenticationPageURI { get; }
        // 각 Social Media에 맞는 Access Token 요청 Endpoint
        abstract protected string AccessTokenURI { get; }
        // 각 Social Media에 맞는 유저 정보 요청하는 Endpoint
        abstract protected string UserInfoURI { get; }

        protected readonly IHttpProvider _httpProvider;
        
        /* 
        생략 
        */

        // Access Token을 이용해 사용자 정보를 받고 성공하면 TResponse 형태의 사용자 정보를 리턴한다.
        public async Task<TResponse> GetUserInfoAsync<TResponse>()
        {
            if (_httpProvider.HasHeader("Authorization") == false)
                throw new InvalidOperationException("AccessToken을 먼저 발급 받아야 합니다.");

            var userInfoResponse = await _httpProvider.GetAsync<TResponse>(UserInfoURI);

            if(userInfoResponse.IsSuccess == false)
                return default(TResponse);

            return userInfoResponse.Body;
        }
    }
}
```

### Google Loging Source Code
[GoogleLoginProvider](https://github.com/psh9508/NolowaBackendDotNet/blob/master/NolowaBackendDotNet/Core/SNSLogin/GoogleLoginProvider.cs)

### KakaoTalk Login Source Code
[KakaoLoginProvider](https://github.com/psh9508/NolowaBackendDotNet/blob/master/NolowaBackendDotNet/Core/SNSLogin/KakaoLoginProvider.cs)
