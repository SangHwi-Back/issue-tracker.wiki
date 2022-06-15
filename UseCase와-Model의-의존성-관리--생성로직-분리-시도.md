## 계기
흐름이 `View -> ViewModel -> UseCase -> Model`로 생성이 되었다.   
하지만, 재사용성을 생각하다 보니 ViewModel -> UseCase -> Model로 가는 와중에 `Static메서드` or `싱글톤`을 쓰게 되었다.  
- ViewModel
~~~swift
    // Simulation Button request REST-API
    func request(_ bindable: ViewBindable, param: Any?) {
        if let button = bindable as? TestButton {
            TestUseCase.shared.requestFromUseCase { result in
                self.output(result, button)
            }
        } else {
            print("It is not TestButton")
        }
    }
~~~

## 문제
분명 의존성을 끊기 위해 프로토콜을 선언했음에도 불구하고 Static이나 싱글톤을 사용함으로써 `서로가 강하게 결합되어 있다는 느낌`을 받았다.  
이는 곧, 우리가 초반에 설정한 `Testable한 코드를 짜는데 많은 걸림돌`이 될 것이라고 생각이 되었고, 해결해보고자 한다.

## 고민
어떻게 하면 재사용성은 유지하면서 `결합을 느슨하게 할 수 있을까?`

## 해결 시도
`프로토콜`을 사용해서 결합을 느슨하게 하고, `Factory Pattern`을 이용해서 의존성과 생성로직을 분리 해보자.

- Setting
~~~swift
enum UseCase {
    case test
}

protocol UseCaseCreator {
    func makeUseCase(type: UseCase) -> UseCaseResponsible
}

struct UseCaseFactory: UseCaseCreator {
    func makeUseCase(type: UseCase) -> UseCaseResponsible {
        switch type {
        case .test:
            return TestUseCase()
        }
    }
}
~~~

- 구현부(ViewModel)
~~~swift
    func request(_ bindable: ViewBindable, param: Any?) {
        if let button = bindable as? TestButton {
            useCaseFactory.makeUseCase(type: .test).requestFromUseCase { result in
                self.output(result, button)
            }
        } else {
            print("It is not TestButton")
        }
    }
~~~

`결론`  
UseCase에 직접적으로 의존하고 있던것을 `UseCaseResponsible`이라는 프로토콜로 의존성을 역전 시켜보았고,  
이를 생성하는 로직마저 `UseCaseCreator`를 채택하는 Factory를 만듬으로써 해결. 

`문제 해결 시도 중 추가 개선사항`  
UseCase가 수정이 될때마다 Case구문을 수정해야함.  
UseCase가 수정이 되어도 `Factory부분의 로직을 변경`안할 수는 없을까?

`해결`  
UseCase는 앱을 설계할때 미리 정해져있는 것이므로 `App이 켜질때 regist`하고 `사용하는 곳에서 Resolve`하면 되지 않을까?  
기존의 팩토리 방식대신에, `DIContainer`의 resolve 와 regist함수를 이용해서 해결해보고자함.


- Container를 추상화하기위해 프로토콜을 선언합니다.
- resolve값을 추상화한 값(프로토콜)을 리턴하기 위해 제네릭 T가 아닌 associatedType인 Value를 리턴합니다. 
~~~swift
protocol Resolvable {
    associatedtype Value
    
    func regist<T>(instance: T)
    func reslove<T>(type: T.Type) -> Value?
}
~~~

- UseCaseContainer가 return 할 값은 UseCase들이 채택하고 있는 UseCaseReponsible입니다.
~~~swift 
class UseCaseContainer: Resolvable {
    typealias Value = UseCaseResponsible
    
    static let shard: UseCaseContainer = UseCaseContainer()
    
    private var useCases: [ObjectIdentifier: UseCaseResponsible] = [:]
    
    func regist<T>(instance: T) {
        let identifier = ObjectIdentifier(T.self)
        guard let useCase = instance as? UseCaseResponsible else { return }
        self.useCases[identifier] = useCase
    }
    
    func resolve<T>(type: T.Type) -> Value? {
        let identifier = ObjectIdentifier(type)
        guard let useCase = useCases[identifier] else { return nil }
        return useCase
    }

    private init() { }
}
~~~ 

- associated Type을 사용했기 때문에 Container를 한번더 Wrapping해주는 객채를 선언합니다.
~~~swift
struct ContainerWrapper<T: Resolvable> {
    
    var container: T?
    
    init(container: T) {
        self.container = container
    }
    
    func regist<P>(instance: P) {
        container?.regist(instance: instance)
    }
    
    func resolve<P>(type:P.Type) -> T.Value? {
        return container?.resolve(type: type)
    }
}
~~~
`구현부`  
- Appdelegate에서 필요한 인스턴스들 regist
~~~swift
    func registDependencies() {
        UseCaseContainer.shard.regist(instance: TestUseCase())
    }
~~~

- 구현할 곳에서 생성 및 함수 호출
~~~swift
var container: ContainerWrapper<UseCaseContainer> = ContainerWrapper(container: UseCaseContainer.shard)
...
...
    func request(_ bindable: ViewBindable, param: Any?) {
        if let button = bindable as? TestButton {
            container.resolve(type: TestUseCase.self)?.requestFromUseCase { result in
                self.output(result, button)
            }
~~~

`비교`
- 초기  
![스크린샷 2022-06-15 오후 3 54 28](https://user-images.githubusercontent.com/80263729/173762631-5af5684b-2faa-48fb-863c-9a368778aa40.png)
- factory 적용  
![스크린샷 2022-06-15 오후 3 54 54](https://user-images.githubusercontent.com/80263729/173762661-4d6396fa-bb18-44de-a474-204556f8c60c.png)
- DIContainer 적용  
![스크린샷 2022-06-15 오후 3 55 00](https://user-images.githubusercontent.com/80263729/173762688-8197be65-a132-4730-ac79-18b4ffc665d3.png)

`결론`  
- 위에서 생겼던 고민과 문제들을 해결 할 수 있다. (생성로직을 변경하지 않고, 추가(regist)만 하면된다)
- Wrapper 객체까지 추상화를 시켜야 느슨한 결합을 만들 수 있을 것 같지만,, 그렇게 하면 또 추상화할 것이 생기기 때문에 함수의 실행만 대신해주는 Wrapper까지로 만족했다.
- 구조가 심히 복잡해진다.

`느낀점 및 배운점`
- 추상화는 끝이 없다. 결국 어딘가는 구체타입을 알아야한다. 마치 폭탄돌리기 같은 느낌이 들었다.
- 추상화를 시도하면 많은 파일들이 생기고 그만큼 복잡해진다. 작은 프로젝트에서는 굳이? 라는 생각이 들 수 있다.
- 결국 답은없다. 프로젝트에 맞춰서 진행하는 것이 베스트이다.


