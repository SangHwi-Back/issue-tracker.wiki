## 앱의 전체적인 구조는 MVVM 을 따르도록 하였습니다.

<figure>
    <div style="flow:left">
        <img alt="Architecture_All" src="https://user-images.githubusercontent.com/65931336/173571707-1b07c6fd-708f-4ac0-8028-a2eb370fff5e.png" width=600px>
        <img alt="Response Manner" src="https://user-images.githubusercontent.com/65931336/173573770-f0764e01-f5bf-4eb3-9bc7-9cc99ebde165.png" width=400px>
    </div>
    <figcaption>앱 전체 흐름 및 응답 방식</figcaption>
</figure>

---

PigBag과 전체적인 흐름에 대해 위와 같이 협의했습니다.

전체적인 앱의 구조를 설명드리고 구현을 최소화하여 소스를 같이 검토해 본 결과 아래와 같은 궁금증이 생겼습니다.

* ViewModel 과 Repository 간의 중개 역할을 하는 객체의 필요성은 동의하나, 그것이 굳이 UseCase 여야 하는지는 모르겠다.
   * Beck : UseCase 는 여러 개의 모델에 접근하는 유일한 객체로 사용할 것이므로 객체의 재사용성을 올릴 수 있음.
   * PigBag : 필요성은 동의. 하지만 그건 굳이 UseCase 없이 Repository나 Service 등으로도 가능한 수준이라고 판단됨.
   - 이 부분에 대해서는 감사하게도 제 의견을 따르도록 해 주시고 이후 수정사항에 대해 논의하는 것으로 하였습니다.
* ViewModel 입장에서 UseCase 에 대한 요청 응답은 escaping closure 으로 전달받고, UseCase 입장에서 Model들에 대한 요청 응답은 Publisher 를 사용해야 하는 이유를 모르겠다.
   * Beck : 각 계층이 가지는 컨셉을 명확히 하기 위해서였음.
   * PigBag : 방식을 나누는 것과 그렇지 않은 것에 큰 차이가 없다고 판단됨.
   - 현재 Repository 영역은 구현해보지 못해서, 더 많은 타입 추상화가 이루어지면서 정확한 판단을 해보기로 함.