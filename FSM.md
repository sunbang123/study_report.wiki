## FSM 유한 상태 기계

- 객체의 상태를 나타내고, 상태에 따라 행동을 다르게 수행하도록 관리함.
- 적 캐릭터의 AI(행동)제어에 많이 쓰임.

1. Idle(대기) 상태
2. Patrol(순찰) 상태
3. Attack(공격) 상태
4. Dead(죽음) 상태

## 예시 코드

```
public interface IEnemyState
{
   void EnterState(EnemyFSM enemy);
   void UpdateState(EnemyFSM enemy);
   void ExitState(EnemyFSM enemy);
}

public IdleState : IEnemyState
{
   public void EnterState(EnemyFSM enemy)
   {
   }

   public void UpdateState(EnemyFSM enemy)
   {
       if(Time.time - enemy.StateEnterTime > 2f)
       {
           enemy.SwitchState(new PatrolState());
       }
   }
     // ...
}

public class EnemyFSM : MonoVehaviour
{
   public Movement2D movement2D;
   private IEnemyState currentState;
   public float StateEnterTime { get; private set; }
   public Vector3 MoveDirection { get; private set; }

    private void Awake()
    {
        movement2D = GetComponent<Movement2D>();
    }

    private void Start()
    {
        SwitchState(new IdleState());
    }

    private void Update()
    {
        currentState?.UpdateState(this);
    }
    
    public void SwitchState(IEnemyState newState)
    {
        currentState?.ExitState(this);
        currentState = newState;
        StateEnterTime = Time.time;
        currentState.EnterState(this);
    }   
     // ...
}


public enum Direction
{
   Up,
   Left,
   Right,
   Down,
   Count
}
```

✅ 상태(State)를 클래스로 나누고, 상태마다 Enter/Update/Exit을 구현한다.

✅ EnemyFSM에서 현재 상태를 관리하며 상태 전환(SwitchState)을 담당한다.

✅ Update에서 현재 상태의 UpdateState()를 호출해 상태마다 다르게 행동하도록 한다.

* * *

- FSM은 하드코딩된 규칙 기반임. 상태를 코드로 직접 정의하고 동작구현한것.
- 딥러닝을 적용시킨다면?

### 딥러닝을 게임 AI에 적용

- 데이터에서 패턴을 학습하도록 모델을 훈련시킴

> FSM 규칙: 모든 상태 전환 로직을 프로그래머가 설계

> 딥러닝 : 데이터를 보고 '플레이어가 근처에 있으면 공격'같은 행동을 학습시킴. 입력(플레이어 위치, 적 체력, 장애물 위치)을 받아서 출력(움직임 방향, 상태전환)을 예측

한마디로, FSM의 상태전환을 딥러닝 모델이 결정하게 하는것임!

```
[딥러닝 모델]
  └─ 입력: 현재 상태, 주변 정보
  └─ 출력: 다음 상태 예측
          예) Attack, Patrol, Idle

[EnemyFSM]
  └─ 상태 전환: 딥러닝 모델의 예측 결과에 따라 상태 전환
  └─ 상태 동작: 상태 패턴 기반으로 코딩 (예: Move, Attack)
```

- 스택 예시: Unity Barracuda(유니티의 ONNX 딥러닝 런타임)

### 모델 학습 방법

- 일반적으로 Python + PyTorch/TensorFlow로 학습한 뒤 모델을 내보내서 (ONNX 등) Unity에서 Barracuda로 불러오는 식을 사용함.

Python에서 강화학습(예: PPO, DQN)으로 적 행동을 학습.

모델을 ONNX로 export.

Unity Barracuda에서 ONNX 모델 로드 후 예측.

* * *

### 비 전투상황에서 

4️⃣ 게임 내 추천 시스템

예: 튜토리얼 중에 플레이어 실력에 맞춰 난이도 추천.

플레이어가 어떤 무기나 캐릭터를 좋아할지 예측.

플레이어의 행동 패턴 분석 → “이런 아이템을 추천해볼까?”로 연결.
