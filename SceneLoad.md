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

<img width="500"  alt="image" src="https://github.com/user-attachments/assets/0b0eeba0-aa9f-4b20-93f6-826e0bfd3fec" />

```
var sceneInfo = new NetworkSceneInfo();
if (scene.IsValid) {
   sceneInfo.AddSceneRef(scene, LoadSceneMode.Additive);
}
```

## 유용한가?

현업에서도 멀티 씬 로드(Multi-Scene Loading)</b>는 특정 상황에서 매우 유용하게 사용되며, 특히 대규모 프로젝트나 모듈화된 구조를 가진 게임에서 자주 활용됩니다. 다만, 모든 프로젝트에서 반드시 사용되는 것은 아니며, 프로젝트의 요구사항과 구조에 따라 다릅니다.

### 멀티 씬 로드가 자주 사용되는 경우
1. <b>UI와 게임플레이 분리</b>
   - UI를 별도의 씬으로 관리하여 게임플레이 씬과 독립적으로 로드 및 업데이트.
   - 예: 메인 HUD, 인벤토리, 맵 UI 등.

2. <b>월드 분할</b>
   - 오픈 월드 게임에서 월드를 여러 씬으로 나누고, 플레이어가 이동할 때 필요한 씬만 로드.
   - 예: `The Legend of Zelda: Breath of the Wild`와 같은 대규모 월드 게임.

3. <b>모듈화된 개발</b>
   - 팀이 여러 씬을 독립적으로 작업할 수 있도록 씬을 분리.
   - 예: 한 팀은 환경 씬을 작업하고, 다른 팀은 캐릭터와 관련된 씬을 작업.

4. <b>씬 전환 효과</b>
   - 씬 전환 중 특정 씬(예: 로딩 화면)을 유지하면서 새로운 씬을 로드.
   - 예: 로딩 화면을 유지하면서 백그라운드에서 게임 씬 로드.

5. <b>특정 기능 분리</b>
   - 게임의 특정 기능(예: 미니맵, 사운드 매니저, 환경 효과 등)을 별도의 씬으로 관리.
   - 예: 사운드 매니저를 별도의 씬으로 두어 모든 씬에서 공유.

---

### 멀티 씬 로드의 장점
- <b>작업 분리</b>: 여러 팀이 동시에 작업할 수 있어 협업 효율이 증가.
- <b>유지보수 용이</b>: 씬이 작고 독립적이기 때문에 디버깅과 유지보수가 쉬움.
- <b>메모리 최적화</b>: 필요한 씬만 로드하고, 불필요한 씬은 언로드하여 메모리 사용량을 줄임.

---

### 멀티 씬 로드의 단점 및 주의점
1. <b>복잡성 증가</b>
   - 여러 씬을 관리해야 하므로 코드와 로직이 복잡해질 수 있음.
   - 씬 간 의존성을 잘 관리하지 않으면 버그가 발생할 가능성이 높음.

2. <b>로드 시간</b>
   - 씬을 비동기로 로드하더라도 로드 시간이 길어질 수 있음. 이를 최소화하려면 씬 크기를 최적화해야 함.

3. <b>씬 간 데이터 공유</b>
   - 씬 간 데이터를 주고받아야 할 경우, `DontDestroyOnLoad` 객체나 ScriptableObject, 또는 Addressables를 활용해야 함.

---

### 현업에서의 사례
- <b>AAA 게임</b>: 오픈 월드 게임이나 대규모 프로젝트에서 멀티 씬 로드는 거의 필수적입니다. 예를 들어, Ubisoft의 게임이나 Rockstar의 게임은 월드를 여러 씬으로 나누어 관리합니다.
- <b>인디 게임</b>: 인디 게임에서도 UI와 게임플레이를 분리하거나, 로딩 화면을 구현할 때 멀티 씬 로드를 자주 사용합니다.
- <b>모바일 게임</b>: 메모리 최적화가 중요한 모바일 게임에서도 필요한 씬만 로드하는 방식으로 멀티 씬 로드를 활용합니다.

---

### 결론
현업에서도 멀티 씬 로드는 <b>프로젝트의 규모와 요구사항</b>에 따라 많이 사용됩니다. 특히, 대규모 프로젝트나 협업이 중요한 경우, 그리고 메모리 최적화가 필요한 환경에서는 매우 유용합니다. 하지만, 작은 규모의 프로젝트에서는 굳이 멀티 씬 로드를 사용할 필요가 없을 수도 있습니다.

프로젝트에서 멀티 씬 로드를 도입하려 한다면, 현재 구조와 요구사항을 기반으로 적합한지 판단하는 것이 중요합니다.