
![image](https://github.com/user-attachments/assets/e30a2ea7-88e1-4d9d-b48e-99cfd4bc4427)

<details open><summary>250417 memo</summary>
unreal4 클래식 레이아웃
F누르면 포커싱됨.

3D기즈모: 변형도구 X Y Z축

유니티에서 씬을 언리얼 엔진에서는 레벨이라고 함.

Unity의 Gizmos:
Unity에서는 Gizmos를 주로 디버깅과 시각화 목적으로 사용합니다.
씬 뷰(Scene View)에서 선, 원, 상자 등을 그려 특정 위치, 방향, 영역을 나타낼 수 있습니다. 물리 시스템, AI 경로, 트리거와 같은 보이지 않는 객체를 디버깅하는 데 유용하며, 최종 게임에서는 보이지 않습니다.

Unreal Engine의 Gizmos:
Unreal에서는 Gizmos를 객체 조작에 사용합니다.
가장 일반적인 Gizmo는 변형 위젯(Transform Widget)으로, 객체를 이동, 회전, 크기 조정할 수 있습니다. 또한 Unity의 Gizmos와 유사한 디버깅 시각화 도구도 제공되지만, "Debug Draw" 등의 용어로 불리는 경우가 많습니다.

마우스휠로 움직이는 속도 조절

Meterial 부모에 들어가면 M_ProbBase등 볼 수 있다.

유니티도 뜯어볼까?

언리얼은 리비전컨트롤을 쓰넹

나나이트: 최적화
루멘

유니티 엔진5에서 생긴거임.

Nanite:보여지는매시를 임의로 엔진내에서 쪼갬 
> 잘린부분을 다 구현할 필요없자나 보이는부분만 렌더링할텐데.
> 멀리있는거(거리에따라) 점같은건 그냥 점으로 찍어.
Lumen:(글로벌 일루미네이션=간접광)
> 레이트레이싱: 빛 추적. 빛은 카메라에서 쏜다!!
> 직접광은 하나하나계산하니까
> 레이트레이싱에 루멘이 합쳐져서 간접광이 생긴거.

엔진에서는 보이는것만 

LOD: Level of Detail
거리에따라서 조정됨

Vertex는 점이야

보통 auto lod로 엔진이 계산해주지만 수동으로 범위조절은됨.

Math Material 표현식이라고함 노드쓴느걸.

디렉셔널 라이트가 태양
렉트라이트 형광등

반도어 각도
어테뉴에이션

alt누르고 움직이면 보이는 화면이 구체로 움직임.
</details>
