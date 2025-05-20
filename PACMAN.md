built-in method

RaycastHit2D hit = Physics2D.Raycast(Vector3 position, Vector3 direction, float distance, LayerMash layer);

position 위치에서 direction 방향으로 distance 거리만큼 layer에만 반응하는 광선을 발사

광선에 충돌하는 오브젝트가 존재하면 hit에 충돌한 오브젝트 정보 저장