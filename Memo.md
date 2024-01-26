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

### blender

https://github.com/sunbang123/sunha_report/assets/93497158/871c018d-b583-4e1b-9df8-002a21ce515d

- 밝은 주황색(몸통)이 메인. shift + LClick으로 선택
- ctrl + L : link/transferdata = 데이터를 연결하거나, 복사함.
- copy modifier을 누르면 modifier가 복사됨.