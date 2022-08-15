# Post Service

## Summary
로그인 유저와 팔로워들의 게시물을 가져오는 기능입니다. 빠른 응답성을 위해 페이징 처리 후 다음으로 사용자가 요청할 것으로 예측되는 다음 페이지를 캐싱해두는 전략으로 사용자에게 빠르게 응답하도록 설계하였습니다. 자세한 소스코드와 캐싱전략은 아래에서 확인 가능합니다.

### Souce Code

[PostService](https://github.com/psh9508/NolowaBackendDotNet/blob/master/NolowaBackendDotNet/Services/PostsService.cs)

### Caching Strategy

1. 가장 처음 Post 조회
    ![Alt Text](https://user-images.githubusercontent.com/32666657/184576671-7572a7e3-3568-406d-9791-312d4d4b91be.png)
2. 다음 페이지 조회 (cache hit)
    ![Alt Text](https://user-images.githubusercontent.com/32666657/184577055-cdb3f2df-294b-4d4e-a729-9c3836747b79.png)
3. 다음 페이지 조회 (cache miss)
    ![Alt Text](https://user-images.githubusercontent.com/32666657/184577148-a3cfd20e-f03b-450a-ad5c-e11d91990f68.png)