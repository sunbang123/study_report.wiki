```
Get-ChildItem -Recurse | Sort-Object Length -Descending | Select-Object FullName, Length -First 10
```

위 명령어를 통해 내가 만약 유니티 파일을 깃에 업로드하려는데 용량이 너무 커서

어떤파일을 lfs에 보낼까 고민될때 큰 파일들을 10개 추려서 볼수있다.

윈도우 명령어이다.

결과화면

<img width="1082" alt="image" src="https://github.com/user-attachments/assets/f77a71a1-0c72-4717-b2cd-d9447473aca3" />
