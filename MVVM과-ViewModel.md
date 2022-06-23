# MVVM 패턴이란?
Model, View, ViewModel 로 이루어져 있으며, 비지니스 로직과 프레젠테이션 로직을 분리하여 유지보수에 용이하게 만드는 패턴

![image](https://user-images.githubusercontent.com/107375981/174484198-cce1da07-bc4a-4dac-807d-f6323846c275.png)

View는 데이터를 요청하기 위해 Model에 접근하지 않고 ViewModel에서 처리를 하게 되고 View에서는 ViewModel의 데이터를 옵저빙하여 View를 변경

ViewModel은 Model에 서버와의 통신을 요청하고 Model에서 처리한 결과를 옵저빙 하여 데이터를 가져옴

그리고 ViewModel은 View의 존재를 몰라야 하며 View를 건드리는 작업 이외의 데이터 처리 작업을 진행함

Model은 View와 ViewModel 둘의 존재를 모르며 요청이 들어온 작업을 처리만 하고 ViewModel이 옵저빙 중인 데이터에 값을 전달함


### ※ 내가 이해한 MVVM요약

View : 물품을 발주하는 고객, 협력사에 물품을 발주하고 사소한 간섭 가능

ViewModel : 수주한 협력사의 직원, 고객이 누군지 모름, 공장에 생산 요청함

Model : 공장 직원, 고객도 모르고 발주서 발행한 직원이 누군지도 모름, 발주서만 보고 생산만 함, 생산 물품을 정해진 창고에 가져다 놓음




# AAC MVVM
MVVM과 AAC MVVM은 전혀 다른 패턴이라고 볼수도 있다

MVVM은 다른 언어도 사용하는 패턴이지만 AAC(Android Architecture Component) MVVM은 구글에서 제공하는 MVVM 패턴이며 안드로이드 개발에서만 사용된다

안드로이드의 생명주기를 의식하고 관리가 가능하도록 만들어져 있다


### AAC MVVM을 사용하는 이유?
기존 MVC, MVP 패턴의 경우에는 View 에서 너무나도 많은 작업을 처리하기 때문에 View가 너무 무거워지며 View와 Model간의 의존성이 높아져 코드 자체도 복잡해짐

위 문제점을 해결하기 위해서 MVVM을 사용하고 그로인해 아래와 같은 효과가 발생함


1. 의존성을 분리하여 View의 부담을 줄여줌

2. 역할 분담으로 인해 코드가 간결해지고 유지보수가 쉬워짐

3. ViewModel을 사용함으로서 View의 생명주기에 따라 리셋되는 데이터를 ViewModel이 관리하여 생명주기에 상관없이 데이터 보존이 가능

4. ViewModel이 Data를 관리함으로써 Memory leak 발생 가능성이 줄어듬(View가 Model에 의존하지 않기 때문)


![image](https://user-images.githubusercontent.com/107375981/174485330-dac1b776-c54f-4b76-9104-3fa57eb19971.png)


위 그림을 보면 View의 생명주기와 상관없이 onCreate 부터 onDestroy 까지 데이터가 보존됨




# ViewModel
ViewModel은 View의 존재를 모르지만 DataBinding을 통해 Data의 변경으로 인한 UI 변경을 처리할 수 있음

이것 때문에 ViewModel이 View를 알고 있는게 아니냐는 오해가 생길 수 있지만(나도 그것때문에 헷갈렷다) 

그런 개념은 아니고 View에서 ViewModel의 Data를 Observing 하는 형식이라고 볼 수 있음

(layout.xml 파일에서 ViewModel을 선언하고 ViewModel 안에 있는 Data를 지정하여 UI를 변경하는 형식이기 때문에 View 가 Observing 하는 형식)

즉, ViewModel은 Data를 통괄적으로 관리하고 필요 시 Model에 요청하며 누군가가(View) Data를 요청 시 전달해주는 도서관 사서같은 그런 존재


ViewModel은 생성자 매개변수를 꼭 필요한 어쩔수 없는 경우가 아니면 받지 않는게 좋음

이유는 구성이 변경될때(예를 들면 화면 회전 등) 활동은 삭제 후 재생성 되어야 하는데 이때 파괴되는 활동에 대한 참조가 발생하여 Memory Leak 가능성이 있음

그래서 일반적으로 Context나 기타 Data 등을 받지 않는것이 가장 좋음

만약 Context가 필요하다면 AndroidViewModel을 사용하여 매개변수로 Application을 받아 사용하는것이 가장 좋음

(그리고 AndroidViewModel을 사용할 경우 전역변수로 Application.Context 를 미리 만들어 둘 경우 메모리 낭비이므로 app을 전역변수로 두고 사용이 필요할때만 app.context를 호출하여 사용하는것이 가장 좋음)


### BaseObservable과 ViewModel의 차이점(extend)
ViewModel Class를 만들면 BaseObservable 와 ViewModel 둘 중 어느것을 extend 해도 ViewModel을 사용할 수 있다

두 클래스의 차이점은 BaseObservable Class는 ObservableField 로 옵저빙을 하고 ViewModel 은 LiveData 로 옵저빙을 한다

ObservableField 는 Lifecycle에 따라 옵저빙 관리가 되지 않고 LiveData는 Lifecycle에 따라 자동으로 옵저빙이 관리된다

[링크 : LiveData와 ObservableField의 차이점](https://seunghyun.in/android/5/)


자세한 사항은 Observing Wiki에서 확인 가능