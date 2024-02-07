### 24-01-31

#### Zombie AI 제작

https://github.com/sunbang123/sunha_report/assets/93497158/2db34ab9-9b38-4e66-be71-52859cdbfc06

> 플레이어를 공격하게 설정
>
> **NavMesh** 로 좀비의 이동경로를 만듦. [참고 메모](/sunbang123/sunha_report/wiki/Memo#zombie)

#### Zombie Survival 완성!

https://github.com/sunbang123/sunha_report/assets/93497158/55b132a8-0252-4552-a692-f0346c563552

> Zombie, Item이 스폰됨.
>
> 필터, 배경음악 추가

### 24-02-01

- Photon Network 공부 [참고 정리](/sunbang123/sunha_report/wiki/Memo#Photon)

### 24-02-03

- Zombie Survival 멀티플레이 완성!

https://github.com/sunbang123/sunha_report/assets/93497158/c9b18410-d666-4714-877c-f0dd8a4bfdc2

> 네트워크 게임 월드 구현
>
> [참고 설명](/sunbang123/sunha_report/wiki/Memo#Photon)

### 24-02-05

#### 창작 게임 제작 시작

- 이름: Physical Battle
- 규칙: 상대방의 Skill을 피하면서 HP를 전부 줄어들게 하면 승리!

#### Dodge 응용

https://github.com/sunbang123/sunha_report/assets/93497158/3bcde5e6-6095-449f-8fc0-b54240002523

- 변경사항: 체력바 추가. Bullet을 맞았을때 Slider value 값이 줄어듦.
  - 가운데 맞았을때 (-35), 측면에 맞았을때 (-10) 전체 체력 100
  - 체력이 0이 되면 게임 오버
  - 맞으면 Scale이 줄어들고 Player 색상이 잠깐 빨간색으로 변함.
  - Critical Hit(가운데 맞았을때)는 애니메이션 2번 발동

### 24-02-06

- Ball Maker 디커플링 스크립트 구상하기