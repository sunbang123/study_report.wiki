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