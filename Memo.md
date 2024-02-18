# Photon

- 서버 종류

> 전용 서버(Dedicated Server)<br>
> 리슨 서버(Listen Server)<br>
> P2P(Peer-to-Peer)

### 네트워크 구현

- remote 전달
- Photon View 컴포넌트 : Player 게임 오브젝트가 네트워크 상에서 식별되게 함. 로컬-리모트 동기화
  - Photon Transform View: 로컬 Player 위치와 회전을 리모트 Player의 transform 컴포넌트에 동기화. Photon View 없이는 동작 불가능
  - Photon Animator View: 위와 같이 애니메이터 컴포넌트를 동기화. Photon View 없이는 동작 불가능
  - Camera Setup : 자신의 게임 오브젝트가 로컬 오브젝트면 시네머신 카메라가 자신을 추적하게 함.
- 로컬 권한 검사
  - photonView.IsMine : 현재 게임 오브젝트가 로컬 게임 오브젝트인 경우 true

#### RPC

- 호스트에 처리를 위임하고 처리 결과를 네트워크를 넘어 클라이언트에 전파하고 실행하게 함.
1. 사용자 B가 발사 버튼을 누름
2. 클라이언트 B -> 호스트 A로 RPC(b.shot()) 전달
3. 호스트 A에서 b.Shot() 실행

- 직렬화 역직렬화

#### Resources 폴더

- 에셋의 사용 여부와 상관없이 항상 메모리에 해당 에셋을 로드함. 실시간으로 에셋을 가져와 씀. 메모리 때문에 사용하지 않는것을 권장.


# Zombie

- 레이캐스트: 보이지 않는 광선을 쏘고 다른 콜라이더와 충돌하는지 검사. 충돌 정보(오브젝트, 위치, 표면 방향)를 생성
- 파티클: 특수 시각 효과를 만드는 시스템 컴포넌트
- FK: 전진 운동학. 부모 조인트(상위 관절)가 움직이면서 자식 조인트(하위 관절)도 움직임.
- IK: 역 운동학. 자식 조인트의 위치를 먼저 결정하고 부모 조인트가 거기에 맞춰 변형됨.
- while 무한 루프문은 코루틴 대기 시간을 지정하는 코드를 적는 것이 과부화를 줄여줌.
  - yield return new WaitForSeconds(0.25f);
- base : 오버라이딩한 메서드 실행
- navMesh: 게임 월드에서 navMeshAgent가 걸어다닐 표면. 정적 게임 오브젝트를 대상으로 구워서 생성함.
- 애니메이터
- GetComponents : 컴포넌트를 2개 이상 불러옴. 배열로 반환함
- 시간의 흐름 기준
- null 검사
- 레이어마스크 코드
- 스크립터블 오브젝트

# Unity Manager Scripts

### GameManager

- 게임의 핵심 로직, 게임 오브젝트의 생성 및 소멸, 게임 상태의 관리, UI 업데이트, 점수 및 레벨 관리, 플레이어 입력 처리 등과 같은 기능.
- 싱글톤(Singleton) 패턴으로 구현된 단일 인스턴스

### UIManager

- HUD Canvas: 게임의 화면 상단에 표시되는 헤드업 디스플레이(HUD) 요소를 관리하는 빈 오브젝트. 플레이어의 상태, 점수, 아이템, 생명 등과 같은 게임 정보를 표시


# Unity C#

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

### 속성

- 함수 위에 적는 대괄호는 주로 특정한 속성(Attribute)을 나타냄.
- 속성의 매개변수가 이름으로 들어감.
- [SerializeField] : 해당 변수가 Inspector 창에서 편집 가능하도록 해주는 속성
- [Header("Custom Section")] : Inspector 창에서 변수들을 그룹화하고 제목을 지정
- [Range(1, 10)] : 해당 변수(myFloat)가 특정 범위 안의 값으로 설정될 수 있도록 함


# blender

https://github.com/sunbang123/sunha_report/assets/93497158/b0a886ff-0d66-4c4f-ae49-99e80f22c3b7

- 밝은 주황색(몸통)이 메인. shift + LClick으로 선택
- ctrl + L : link/transferdata = 데이터를 연결하거나, 복사함.
- copy modifier을 누르면 modifier가 복사됨.

<img width="184" alt="image" src="https://github.com/sunbang123/sunha_report/assets/93497158/bb0651e1-7422-48de-96e9-13438dc3412e">

- mirror object는 거울 반사 기준이 될 오브젝트를 표시

https://github.com/sunbang123/sunha_report/assets/93497158/ac404c3a-0ee3-43ca-8217-12e7bf7baf27

- ctrl + A -> scale : 모든 scale을 1:1로 바꿔준다! 에러가 안나게 함.

<img width="224" alt="image" src="https://github.com/sunbang123/sunha_report/assets/93497158/d2b03eb2-9861-4375-ab0f-dd5af5163ee3">

- set origin -> origin to 3D cursor: origin(주황점) 위치를 3D커서 원 안에 둠
- Shift로 물체를 선택한 뒤 ctrl + p set parent to object를 하면 마지막에 선택한 물체를 부모로 다른 물체들이 연결됨
