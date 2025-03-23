## Unity 내장 벡터

<details>

<summary>자세히보기</summary>

Unity의 내장 벡터란, Unity의 `Vector3` 구조체에 자주 사용되는 방향을 표현한 미리 정의한 상수들입니다.

### 기본 방향 벡터
```csharp
// 축 방향
Vector3.right   = new Vector3(1, 0, 0)    // X축 양의 방향
Vector3.left    = new Vector3(-1, 0, 0)   // X축 음의 방향
Vector3.up      = new Vector3(0, 1, 0)    // Y축 양의 방향
Vector3.down    = new Vector3(0, -1, 0)   // Y축 음의 방향
Vector3.forward = new Vector3(0, 0, 1)    // Z축 양의 방향
Vector3.back    = new Vector3(0, 0, -1)   // Z축 음의 방향

// 특수 벡터
Vector3.zero    = new Vector3(0, 0, 0)    // 영벡터
Vector3.one     = new Vector3(1, 1, 1)    // 모든 성분이 1인 벡터
```

### 벡터 연산 예시
```csharp
// 스칼라 곱
Vector3 doubleUp = Vector3.up * 2;        // (0, 2, 0)

// 벡터 덧셈
Vector3 diagonal = Vector3.right + Vector3.up;  // (1, 1, 0)

// 벡터 뺄셈
Vector3 downRight = Vector3.right - Vector3.up; // (1, -1, 0)

// 정규화 (크기가 1인 벡터로 만들기)
Vector3 direction = new Vector3(3, 4, 0);
Vector3 normalized = direction.normalized;  // 크기가 1인 방향 벡터
```

### 자주 사용되는 벡터 속성/메서드
```csharp
Vector3 myVector = new Vector3(3, 4, 0);

// 벡터의 크기
float magnitude = myVector.magnitude;       // 5 (피타고라스 정리)
float sqrMagnitude = myVector.sqrMagnitude; // 25 (크기의 제곱, 더 효율적)

// 두 벡터 사이의 거리
float distance = Vector3.Distance(Vector3.zero, myVector);

// 두 벡터 사이의 각도 (도수법)
float angle = Vector3.Angle(Vector3.right, myVector);

// 선형 보간 (Linear Interpolation)
Vector3 start = Vector3.zero;
Vector3 end = Vector3.one;
Vector3 halfway = Vector3.Lerp(start, end, 0.5f); // 두 점 사이의 중간점
```

### 주요 사용 사례
```csharp
// 오브젝트 이동
transform.position += Vector3.right * Time.deltaTime; // 오른쪽으로 이동

// 오브젝트 회전
transform.Rotate(Vector3.up * 90); // Y축 기준 90도 회전

// 레이캐스트 방향 지정
Physics.Raycast(transform.position, Vector3.down, 10f); // 아래 방향으로 레이 발사

// 오브젝트 간 방향 구하기
Vector3 direction = (target.position - transform.position).normalized;
```

### 중요한 팁
1. 성능 최적화:
```csharp
// 비교 시 magnitude 대신 sqrMagnitude 사용 권장
float sqrDist = (target.position - transform.position).sqrMagnitude;
if (sqrDist < 100f) // 거리가 10 이하인지 체크
{
    // 실행 코드
}
```

2. 벡터 정규화:
```csharp
// 방향만 필요할 때는 반드시 정규화
Vector3 direction = (target.position - transform.position).normalized;
```

</details>