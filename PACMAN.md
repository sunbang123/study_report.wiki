built-in method

RaycastHit2D hit = Physics2D.Raycast(Vector3 position, Vector3 direction, float distance, LayerMash layer);

position 위치에서 direction 방향으로 distance 거리만큼 layer에만 반응하는 광선을 발사

광선에 충돌하는 오브젝트가 존재하면 hit에 충돌한 오브젝트 정보 저장

localEulerAngles : 부모 오브젝트를 기준으로 한 로컬 좌표계의 회전값(Euler각도)을 반환하는 Unity의 Transform 속성