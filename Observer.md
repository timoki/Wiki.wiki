# 옵저버란?

MVVM 패턴을 사용하면 아키텍쳐 구성요소 간 각자의 활동을 하는데 View는 ViewModel을 알고 있지만 ViewModel은 View를 모르기 때문에(단방향 의존성)
ViewModel에서 Data가 변경되었을 때 View에 전달이 불가능해 진다.

그래서 View에서는 ViewModel의 Data를 감시하다가 변경이 감지되면 변경된 Data를 가져올 수 있고, 이때 감시하도록 연결하는것을 옵저버라고 한다.
(예시로 View 와 ViewModel 을 작성한것이며 ViewModel 과 Model(repository) 간의 관계도 성립될수 있고 기타 다른 경우에도 적용 가능하다)

[링크 : 옵저버를 정의한 구글 공식 개발문서](https://developer.android.com/reference/androidx/lifecycle/Observer)

위 링크를 보면 정말 간단한 설명이 되어있다.

[LiveData 에서 받을 수 있는 간단한 콜백입니다]

옵저버를 제대로 이해할려면 LiveData를 이해하여야 된다.



# Observable, LiveData, Channel, Flow

옵저버를 사용하는 방법은 간단하다.

관찰 가능한 객체를 선언하고 객체를 관찰한다는 뜻의 옵저버를 선언한다.
그리고 선언한 객체에 값을 넣어주면 옵저버로 Callback이 전달된다.

일반적으로 사용하는 String, Integer, Boolean 객체에 값을 변경한다고 해도 객체를 관찰할 수는 없다.
관찰을 가능하게 하는 별도의 객체를 사용하여야 하고 아래에 객체별 설명을 한다.

## Observable
Observable를 사용할려면 RxJava를 사용하여야 하고 DataBinding이 필수 사항이다.

[링크 : Observable에 관련된 설명](https://blog.yena.io/studynote/2020/10/23/Android-RxJava(2).html)

관찰이 가능한 객체이며 ObservableField, ObservableInt, ObservableBoolean 등 종류가 다양하다

## LiveData
LiveData를 사용할려면 Lifecycle종속성을 추가하여야 한다.

Observable과 다른점은 Observable은 관찰자의 생명주기에 따라 해제를 직접 해야하지만
LiveData는 관찰자의 생명주기에 따라 자동으로 관찰을 중지하거나 다시 관찰을 시작한다.

그리고 관찰자의 생명주기가 비활성화 되었다가 활성화 될 경우 자동으로 최신 데이터를 관찰자에게 전달해 준다.

이렇게 생명주기와 연동되어 Memory Leak이 없고 싱글톤 패턴을 사용하는 개체를 확장하여 리소스를 공유할 수 있다.

[링크 : LiveData에 관련된 설명](https://velog.io/@jojo_devstory/Android-LiveData...%EB%84%8C-%EB%88%84%EA%B5%AC%EB%83%90)

## Coroutine Channel
Channel 은 코루틴 간 데이터를 send / recive 하기위한 스트림이다.

한쪽에서 send 한 값을 recive 를 통해 받기위해 Channel을 사용한다.

![image](https://user-images.githubusercontent.com/107375981/174949550-c522d003-43c4-4691-9cad-e58f8a5394c3.png)

Channel은 기본적으로 suspend 형식이라서 비동기적 처리가 되고 더이상 처리가 필요 없을때는 close() 나 cancel() 로 꼭 닫아주어야 한다.

    close()
    
    * Channel이 보낼 수 있는 데이터를 모두 소비한 후 Channel을 닫는다. 예를 들어 0 부터 100까지 send() 하는 중 50에서 close()를 호출하면 100까지 받은 후 채널이 닫힌다.

    cancel()

    * Channel을 즉시 닫고 남은 작업을 무시한다.

Channel은 보통 한번만 전송되는 작업에 적합하며(클릭 이벤트 같은) 그 외의 작업은 Channel 보다는 아래의 Flow가 더 적합할 수 있다

## Coroutine Flow
Coroutine Flow는 이름에서 알 수 있듯 비동기 식 데이터 스트림이다.

데이터를 생산하여 보내는 Producer 구간, 데이터를 상황에 맞게 변환하는 Intermediary 구간, 데이터를 최종적으로 받는 Collect 구간이 있다.

Flow는 기본적으로 Cold Stream 이며 Hot Stream 이 필요할 경우 stateIn 혹은 shareIn 함수를 통해 StateFlow, SharedFlow로 변환하여 사용하여야 한다.

[링크 : Coroutine Flow에 관련된 설명](https://kotlinworld.com/175)

### StateFlow
현재상태(State)를 다루어 상태값 변경을 관찰하기에 적합한 Flow이다.

StateFlow는 Hot Stream 이며 생성 시 무조건 초기값이 필요하다.

value 를 통해 현재 값을 설정하고 가져올 수 있고, 내부적으로 값을 합치기 때문에 동일한 값을 2번 발행하지 않는다.(Default Distinct)

### SharedFlow
Event를 관찰하기에 적한한 Flow이다.

BroadCast 방식으로 값을 공유하기 때문에 모든 Collector가 동일한 값을 얻을 수 있지만, value 로 값을 얻어오지는 못한다(개별구매 안됨, 구독해야 정기배송 해줌)

아래와 같은 3개의 인자가 존재한다.

   replay : 0이상의 인자를 넣을수 있지만 자주 사용하는것은 0, 1 두개 / 0일경우 collect 이후(구독 이후)에 변경된 데이터부터 전달받으며 1일경우 collect 직전 변경된 데이터도 전달받는다

   extraBufferCapacity : replay 외의 Buffer 개수 지정, replay + extraBufferCapacity 만큼이 BufferSize 가 되며 Buffer 공간이 채워지지 않으면 emit 이 suspend(일시중지) 되지 않는다

   onBufferOverflow : Buffer 가 가득 찼을 때 수행하는 옵션을 지정한다.

      [BufferOverflow.SUSPEND: emit이 blocking되며, buffer의 빈 공간이 생겨야 진행 된다.(컴퓨터 다운로드 하다가 용량 가득차면 중지되는 그런 개념인듯)

      BufferOverflow.DROP_OLDEST: 오래된 값을 삭제하고, 새로운 값을 넣는다.

      BufferOverflow.DROP_LASTEST: 최근 값을 삭제하고, 새로운 값을 넣는다.]


### Collect, CollectLatest
Flow는 Coroutine에서 만든 기능이기 때문에 서버 통신 시 suspend 함수로 진행하여야 한다.

Collector가 데이터를 수집하는 중에 새로운 요청이 들어오면 기존 요청이 다 처리되기 전 일시중지 상태로 있다가 요청이 처리된다.

이런 방식은 중간에 있는 요청이 너무 많은 시간을 소요할 경우 뒷 요청은 한없이 밀리게 된다.

이럴때는 collect 대신 collectlatest 를 사용하면 해당 현상이 해결된다.

collectlatest는 기존 요청이 진행중이더라도 새로운 요청이 들어오면 기존 요청을 중지하고 새로운 요청을 진행하게 된다.

그래서 사용자는 항상 최신 데이터를 빠른 속도로 볼 수 있다.

물론 collect 와 collectLatest는 각자의 역할이 있다. 만약 페이징을 처리해야 한다면 collectLatest를 사용한다면 중간 데이터가 사라져 버릴수 있다.

이럴때는 Buffer를 사용하여 발행과 소비의 속도를 조절해 주는것도 방법이다.

### Flow와 StateFlow
설명을 들은걸 제대로 기억 못할수도 있는데 일단 설명 들었던 건

***
      Flow 를 사용할때 collect 는 한번 요청하면 cancel 을 하기 전까지는 앱이 죽을때까지 계속 돌아간다.

      그래서 불필요한 메모리 낭비가 발생하게 되는데 StateFlow 의 Distinct 속성으로 인해 이 점을 방지 할 수 있다.
***

위 말이 이해가 되지 않아 다시 해당 부분에 대해서 찾아봤는데

Flow 는 Stream 역할만 수행하며 Holer를 따로 만들어서 emit 해야 한다.

ViewModel 을 써서 불필요한 API 호출을 줄이더라도 결국 Holder 를 따로 만드는것에 있어서 Fetching Logic 을 별도로 만들고 보일러 플레이트 코드를 유발한다.

StateFlow 는 Stream 역할을 수행함과 동시에 Holder 역할도 같이 수행할 수 있다.

결국 Flow, LiveData 를 따로 쓰지 않고 하나로 통일하여 사용할 수 있고 UI는 단순히 StateFlow 를 구독함으로서 서버에 재요청 하지 않고 화면을 변경할 수 있다.

쉽게 풀어서 Flow 를 사용할때는 collect() 를 호출 할때마다 데이터를 계속 요청하고 StateFlow 는 최초 collect() 할때 Holder 에 저장 후 이후 collect() 시 Holder 에 담긴 데이터를 return 하게 된다.(API 호출량 대폭 감소)