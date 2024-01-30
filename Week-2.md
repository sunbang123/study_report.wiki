### 2024-01-17

#### Dodge 게임 규칙 수정

https://github.com/sunbang123/sunha_report/assets/93497158/d03436bb-2a45-4e4e-b863-0a229dffb6ff

> 플레이어의 겉면에 닿았을때: 점수 -100, 빨간색으로 변경

> 플레이어의 핵심에 맞았을때: 게임 오버

#### 추가하고 싶은 부분
- hp 닳는 기능 추가하기. 색상 빨간색으로 변경됬다가 몇 초 지나서 파란색으로 돌아오기
- 핵심 맞았을때 크리티컬 이펙트 효과 주기

### 2024-01-19

#### 유니런 완성!

https://github.com/sunbang123/sunha_report/assets/93497158/17850304-4afd-488d-aa97-b4da7062a1f4

### 2024-01-20

#### 좀비 서바이벌 제작 시작

> 플레이

- 플레이어는 다가오는 좀비를 기관총으로 쏘고 점수를 모으면서 살아남음.

> 기능

1. 좀비는 일정 주기로 생성. 시간이 지날수록 한번에 많은 좀비가 생성
2. 좀비는 플레이어의 위치를 주기적으로 파악. 최적의 경로로 플레이어 추적
3. 좀비의 이동 속도와 공격력, 체력은 랜덤지정
4. 강하고 빠른 좀비일수록 피부 색깔이 붉어짐

#### Blender 2회차

<img width="365" alt="image" src="https://github.com/sunbang123/sunha_report/assets/93497158/a4316c34-04a8-4ade-9194-879eb55215b0">

### 2024-01-23

#### 좀비 서바이벌 제작 2회차

https://github.com/sunbang123/sunha_report/assets/93497158/6984e129-e349-424c-898d-aa344bf79bf6

> cine machine 컴포넌트로 brain camera와 virtual camera를 배치하여 캐릭터가 움직일때마다 화면이 이동하도록 만듦.

##### 시네머신의 원리
- 브레인 카메라(Brain Camera): 게임 월드를 촬영함.
- 가상 카메라(Virtual Camera): 브레인 카메라의 분신역할. 활성화와 비활성화를 통해 설정값과 위치를 제공함. 가상 카메라의 컴포넌트는 Follow 필드와 Look At필드를 사용함.

  - Follow 필드: 카메라가 움직이면서 추적할 대상을 할당
  - Look At 필드: 카메라가 회전하면서 조준할 대상을 할당 

#### 창작 게임 제작 시작!
- 게임 이름: Ball Maker
- 게임 규칙: 추락하는 같은 모양의 공을 합쳐서 큰 공을 만듦. 공을 떨어트릴때마다 점수가 오름.
- 참고: [멜론메이커](https://play.google.com/store/apps/details?id=com.superbox.aos.suikagame&hl=ko&gl=US)

https://github.com/sunbang123/sunha_report/assets/93497158/b982232b-ec7f-44c4-8d67-09343d186661

> 공 생성, 떨어트리기 구현. 