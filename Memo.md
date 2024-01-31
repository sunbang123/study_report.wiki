# Zombie

### 24-01-31
- while 무한루프문 yield return new WaitForSeconds(0.25f);
- 파티클효과
- base : 오버라이딩한 메서드 실행
- navMeshAgent
- 애니메이터
- GetComponents : 컴포넌트를 2개 이상 불러옴. 배열로 반환함
- 시간의 흐름 기준
- null 검사
- 레이어마스크 코드
- 스크립터블 오브젝트
- 서버 종류
> 전용 서버(Dedicated Server)<br>
> 리슨 서버(Listen Server)<br>
> P2P(Peer-to-Peer)
* * *

### 자동구현 프로퍼티 C#

```
public float move { get; private set; }
```
- 위 코드는 아래 코드를 간략화 한것
```
public float move {
 get { return m_move; }
 private set { m_move = value; }
}

private float m_move;
```

* * *

# blender

https://github.com/sunbang123/sunha_report/assets/93497158/b0a886ff-0d66-4c4f-ae49-99e80f22c3b7

- 밝은 주황색(몸통)이 메인. shift + LClick으로 선택
- ctrl + L : link/transferdata = 데이터를 연결하거나, 복사함.
- copy modifier을 누르면 modifier가 복사됨.

<img width="184" alt="image" src="https://github.com/sunbang123/sunha_report/assets/93497158/bb0651e1-7422-48de-96e9-13438dc3412e">

- mirror object는 거울 반사 기준이 될 오브젝트를 표시

https://github.com/sunbang123/sunha_report/assets/93497158/ac404c3a-0ee3-43ca-8217-12e7bf7baf27

- ctrl + A -> scale : 모든 scale을 1:1로 바꿔준다! 에러가 안나게 함.