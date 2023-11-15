프로젝트를 수행하면서 RxSwift를 도입한 이유에 대해서 간단하게 정리해보겠습니다!
먼저 RxSwift가 무엇인지에 대해서 알아봅시다.

## RxSwift란?

Reactive Programming을 구현하기 위한 라이브러리로 Observable Stream을 이용해서 비동기 프로그래밍을 수행할 수 있습니다.
여기서 Stream이란 데이터가 흐르는 통로라고 생각할 수 있고 Observable은 해당 통로에 데이터를 방출하는 역할이라고 생각할 수 있습니다.
비동기적인 코드라는 것은 해당 코드의 결과를 기다리지 않기 때문에 언제 끝나는지 알 수 없습니다.
따라서 해당 코드가 끝났을 때 알림을 받아서 처리를 해주어야 하는데 이때 Reactive Programming에서의 Stream을 구독하고 데이터가 흘러왔을 때 반응해서 처리하는 방식입니다.
간단하게 RxSwift에 대해서 알아보았고, 이제 본격적으로 왜 RxSwift를 도입하게 되었는지 얘기해보겠습니다.

## 비동기 처리방식

첫 번째 이유는 비동기 처리방식에 있습니다.
위에서 얘기한 것 처럼 비동기 처리방식이란 비동기 코드가 끝났을 때 어떻게 처리할 것인지에 따른 방법들입니다.
처음 제가 사용했던 방식은 completion handler라고 불리는 콜백 함수를 이용하는 것입니다. escaping closure를 이용해서 코드 블럭을 전달하고 비동기 코드가 끝났을 때 해당 코드 블럭을 호출하는 방식입니다.

아래와 같은 코드처럼 사용할 수 있습니다.

```swift
private func saveCurrentUserInformation(token: String, username: String) {
        let request = UserRelatedRequestFactory.makeGetMyInformationRequest(token: token)
        let userInformationRepository = UserInformationRepository()
        userInformationRepository.saveUsername(with: username)
        
        networkManager.request(endpoint: request) { result in
            switch result {
            case .success(let data):
                guard let deserializedData: GetMyInformationResponseDTO = try? self.decode(from: data)
                else {
                    return
                }
                
                let nickname = deserializedData.data.myNickname
                userInformationRepository.saveNickname(with: nickname)
                
                guard let imageUrl = URL(string: deserializedData.data.myImageUrl) else {
                    return
                }
                
                ImageProvider.shared.fetch(from: imageUrl) { result in
                    switch result {
                    case .success(let data):
                        userInformationRepository.saveProfileImage(with: data)
                    case .failure(let error):
                        print(error)
                    }
                }
            case .failure(let error):
                print(error)
            }
        }
    }
```

위 코드의 흐름을 간단하게 설명하면 서버를 통해서 User의 정보를 가져오고 프로필 이미지의 URL을 이용해서 사진을 가져온 다음 저장하는 로직입니다.
한눈에 봐도 뎁스가 깊어지고 가독성 측면에서 좋지않습니다. 
프로젝트에서 순차적으로 호출해야 하는 API가 많이 있었고 completion handler를 계속 사용한다면 위와 같은 단점이 확장이나 유지보수에 있어서 발목을 잡을 수 있다고 생각했기 때문에 RxSwift를 도입하게 되었습니다.
그럼 RxSwift를 도입했을 때 어떻게 바뀌었는지 비교해보겠습니다!

```swift
private func fetchMyInformationFromNetworking() -> Observable<UserInformation> {
        let builder = UserRelatedRequestBuilderFactory.makeGetMyInformationRequest()
        var username: String = ""
        
        return networkManager.request(builder)
            .do { username = $0.data.myNickname }
            .compactMap { URL(string: $0.data.myImageUrl) }
            .flatMap { ImageProvider.shared.fetch(from: $0) }
            .map { UserInformation(profileImage: $0, nickname: username) }
            .do { self.upsertUserInformation(with: $0) }
    }
```

RxSwift에는 Operator라는 개념이 존재합니다. Stream을 따라서 데이터가 흐를때 Operator를 통해서 해당 데이터를 가공할 수 있는 개념입니다.
위 코드를 보면 Operator를 통해서 간단하고 가독성 좋은 코드를 작성할 수 있었습니다.
그리고 코드를 읽을 때에도 기존의 completion handler와 달리 위에서 아래로 동기적으로 읽을 수 있는 그런 장점이 있었습니다.
그럼 Combine말고 왜 RxSwift를 사용했느냐 라는 의문이 들 수도 있습니다.
그 의문에 대한 해답은 UI 이벤트 처리에 있습니다.

## UI 이벤트 처리

두 번째 이유는 바로 UI 이벤트 처리입니다.
UIKit에서 대표적으로 UI 이벤트를 처리하는 방식은 target-action, delegate 패턴입니다.

<p align="center"><img src="https://github.com/lxodud/HeartHub/assets/85005933/fb73ef79-7eb6-49b9-b0d8-fe500fee094f" width="300"></p>

위와 화면에는 각각의 UI 요소들이 유기적으로 연결되어 있고 이를 target-action, delegate로 처리하게 된다면 delegate 메서드나 action 메서드에 많은 조건문이 생기고, 특정 이벤트를 확장하거나 유지보수할 때 어떤 메서드에서 처리하고 있는지 디버깅하기 쉽지않습니다.
그리고 target-action과 delegate을 중복해서 사용하기 보다는 하나의 방식으로 통일하고 싶은 니즈도 있었습니다.
RxSwift에는 RxCocoa라는 개념이 있는데 위 문제를 해결하기에 가장 적합하다고 생각했습니다.
RxCocoa란 UI 요소도 스트림을 통해서 이벤트를 방출하는 Observable로 바라보고 해당 스트림을 구독한 다음 이벤트가 스트림을 통해서 전달될 때 반응해서 처리할 수 있는 방식입니다.
RxCocoa를 적용하게 되면서 앱에 전체적인 UI 이벤트 처리를 통일할 수 있었고 MVVM을 사용함에 더욱 적합한 코드를 만들 수 있게 되었습니다.

지금까지 프로젝트에 RxSwift를 적용하게 되었던 경험이었습니다!!