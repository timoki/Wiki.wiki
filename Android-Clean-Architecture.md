# Architecture?
프로그래밍의 아키텍처란 소프트웨어에서 지켜야 하는 원칙으로 구현되어야 하는 구조 라는 뜻이다.

이 원칙이라는건 결국 소프트웨어의 본질을 지켜야 한다는 말이고 구조가 유연해야 된다는 말이다.

완성된 소프트웨어에 기능을 추가하거나 수정할 때 코드를 뒤엎어야 되는 상황이면 유연하지가 않다. 그래서 어떠한 상황에서도 간단하게 유지보수를 할 수 있게 만들어야 한다.

아키텍처에서 가장 중요하게 생각하는 요소는 개발, 배포, 운영, 유지보수 4개가 있고 이 모든 사항이 쉽게 진행 된다면 훌륭한 아키텍처라고 볼 수 있다.

# Clean Architectue
일단 설명하기 전 말하자면 Clean Architecture는 소프트웨어 프로그래밍에 적용되는 개념이며 안드로이드에서는 구조가 다르다.

## Original
![image](https://user-images.githubusercontent.com/107375981/175195882-3d16bdf3-be73-4c75-a79d-5f121d361aaf.png)

위 구조도는 오리지날 클린 아키텍처의 구조도이며 안드로이드 클린 아키텍처와는 조금 다른 구조를 띄고 있다.

## Android
클린 아키텍처를 이해하기 위해서는 먼저 MVVM 패턴에 대해 이해를 하고 있어야 한다.

[링크 : MVVM과 ViewModel](https://github.com/timoki/Wiki/wiki/MVVM%EA%B3%BC-ViewModel)

![그림1](https://user-images.githubusercontent.com/107375981/175500962-6964becd-0459-4941-8269-73f20149d71d.png)

위 이미지를 보면 오리지날 클린 아키텍처와는 조금 다른 구조를 가지고 있다.

안드로이드 클린 아키텍처 구조는 Entity 구조를 따로 두지않고 Presentation, Domain, Data 총 3개의 구조로 나눈다.

3개 구조는 모듈로 나눠서 만들어야 되는데 이유는 각 레이어마다 Gradle 세팅을 다르게 해야 하기 때문이다.(아래 레이어 설명의 * 항목 참조)

의존하는 레이어를 Gradle에서 implementation 하여 사용한다.

### Presentation
* view, viewmodel, di 등으로 구성된다.

* 화면과 입력에 대한 처리 등 UI와 직접적으로 관련된 부분을 담당한다.

* Presentation 레이어는 Domain과 Data 레이어를 포함하고 있다.(Domain, Data 둘다 알고 있음)

![image](https://user-images.githubusercontent.com/107375981/175220556-cef20445-09aa-49d9-9d3b-dc279ebeea17.png)

    DI - [Wiki DI 참고](https://github.com/timoki/Wiki/wiki/Dependency-Injection(DI))

    View - Activity, Fragment 등으로 구성 / UI 변경시에만 관여

    ViewModel - [Wiki ViewModel 참고](https://github.com/timoki/Wiki/wiki/MVVM%EA%B3%BC-ViewModel)

### Data
* api, datasouce, Database, dao, entity, repository Impl, mapper, model 등으로 구성된다.

* Remote(서버) 또는 Local(Cache, Room) 과 통신하여 데이터 CRUD 하는 역할.

* androidX 의존성이 없어야 한다.(*)(원래는 Room 도 androidX 지만 Sqlite를 그대로 쓰기에는 힘듬)

* Domain 레이어를 포함하고 있다.(Domain은 알고 있지만 Presentation은 몰라야함)

![image](https://user-images.githubusercontent.com/107375981/175220989-5961860d-2e4d-459a-bcf4-dcbe25592f13.png)

    Api - Retrofit 같은 API Service 등 Remote에서 가지고 오는 데이터

    DataSouce - 데이터가 어디에서 오는지 정리해주는 역할, Interface와 Impl Class로 나눔, Remote와 Local로 나눔(즉 Remote Inteface, Remote Impl, Local Interface, Local Impl 4개로 구성됨)

    Database - Local Database 를 정의하고 DAO를 반환함

    Dao - Room CRUD 를 정의함

    Entity - Local Database 와 연동되는 Local DataClass

    Repository Impl - Domain 레이어의 Repository를 구현한 Class

    Mapper - Room 혹은 Api 데이터를 UI 작업에 맞게 변환하거나 반대의 경우(Room이나 API에 저장)에 서로의 데이터를 가공하여 바꿔주는 역할

    Model - Remote(API) 와 연동되는 Remote DataClass

### Domain
* 애플리케이션의 비즈니스 로직을 포함하고 비즈니스 로직에서 필요한 Model 과 UseCase를 포함하고 있다.

* Domain 레이어는 Presentation, Data 레이어와 어떤 의존성도 맺지 않고 독립적이다.(Presentation, Data 레이어를 몰라야함)

* 순수 Kotlin 혹은 Java 로만 구현해야한다.(*)

* model, repository, usecase 등으로 구성된다.

![image](https://user-images.githubusercontent.com/107375981/175222908-1595adef-e0eb-48fc-8d19-17848caaeee5.png)

    Model - UI 작업에 쓰일 데이터클래스 / Data 레이어에서 Entity 혹은 Model이 Mapper로 인해 변환되어 Presentation으로 전달된다.

    Repository - Remote / Local 로 전송할(Data 레이어에서 작업하여 Presentation으로 전달할) 작업들을 정의한 Interface

    Usecase - 행동들의 최소단위 / Repository는 한 페이지에서 어떤 API를 쓸지 모두 정리한 느낌이라면 UseCase는 그 정리한 내용을 하나하나 다시 재정리 한 느낌

    UseCase는 개별 기능 단위를 하나의 Class로 표현한다. 

    UseCase는 보통 프로젝트 개발 시작 시 전체적으로 구성하는게 보통이다. 

    그리고 이름만 보면 어떤 기능인지 알 수 있게 네임을 지어야 한다(예를 들면 GetUserInfoRemoteUseCase -> API 서버에서 유저정보를 가져옴)

즉 Presentation -> Data -> Domain 방향으로 의존성을 가지고 있다.

작업 순서를 그려보자면

    * View에서 요청(Request)
                                         (만약 Local에 데이터가 있다면)
    Activity -> ViewModel -> UseCase -> Repository -----> LocalDataSource -> Dao 
                                              │
                                              │ (Local에 없으면 서버 요청)
                                              └---------> RemoteDataSource -> Retrofit

    * 응답(Response)

    Dao -> LocalDataSource --------┐
                                   ├-> Mapper -> Repository -> Usecase -> ViewModel -> View UI 변경
    Retrofit -> RemoteDataSource --┘

이렇게 볼 수 있다.

위 예제에서 볼 수 있듯이 Local에 먼저 요청 후 없으면 Remote에 요청하는 것을 볼 수 있다.

이게 클린 아키텍처를 쓰는 이유중 하나인데, 잦은 API 요청은 돈도 많이 들고 좋지 않다.

그래서 최초 한번은 API를 호출하고 응답받은 데이터를 Room, Chace에 저장하게 된다.

그러면 사용자가 해당 페이지를 나갔다가 다시 왔을때 API를 다시 호출하지 않고 Local에 저장된 데이터를 들고 올 수 있는 것이다.

[링크 : 클린아키텍처 설명](https://jungwoon.github.io/android/2021/04/12/Android-CleanArchitecture.html)

[링크 : 클린아키텍처 설명2](https://youngest-programming.tistory.com/484)

