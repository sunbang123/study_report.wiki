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