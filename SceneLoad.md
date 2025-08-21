## 멀티 씬 로드(Multi-Scene Loading)

- 활성화된 씬에 추가로 특정 씬을 로드할수 있음.
- UI와 게임플레이를 분리할수 있고 모듈화된 씬 관리에 유용하다.

##### 과부화 줄이는 방법

- 씬 크기 최적화: 씬을 작고 모듈화하고 필요한 리소스만 포함하도록 설계하기
- 비동기 로드 사용: SceneManager.LoadSceneAsync를 사용하여 씬을 비동기로드 하면 메인 스레드의 부하를 줄임
- 필요한 씬 언로드: 필요하지 않은 씬은 SceneManager.UnloadSceneAsync를 사용해 메모리확보
- 리소스 공유: Addressables 또는 AssetBundle을 사용, 씬 간 리소스 공유하거나 중복 줄이기
- 씬 활성화 관리: 필요하지 않은 씬은 비활성화. 특정 씬만 활성화 유지
- 프로파일: Unity Profiler를 사용, 성능 병목현상 분석 최적화하기

##### 예제

```
// 2025-08-21 AI-Tag
// This was created with the help of Assistant, a Unity Artificial Intelligence product.

using UnityEngine;
using UnityEngine.SceneManagement;

public class MultiSceneLoader : MonoBehaviour
{
    void Start()
    {
        // 현재 씬에 추가로 "SceneA"와 "SceneB"를 로드
        SceneManager.LoadScene("SceneA", LoadSceneMode.Additive);
        SceneManager.LoadScene("SceneB", LoadSceneMode.Additive);
    }
}
```

##### Fusionbootstrap.cs 스크립트 파일에서 사용하는 모습

<img width="224" height="194" alt="image" src="https://github.com/user-attachments/assets/0b0eeba0-aa9f-4b20-93f6-826e0bfd3fec" />

```
var sceneInfo = new NetworkSceneInfo();
if (scene.IsValid) {
   sceneInfo.AddSceneRef(scene, LoadSceneMode.Additive);
}
```
