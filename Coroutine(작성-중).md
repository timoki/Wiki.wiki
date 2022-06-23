# Coroutine

[링크 : Coroutine Github](https://github.com/Kotlin/kotlinx.coroutines)

코루틴은 비동기식 프로그래밍을 편하게 할 수 있게 지원하는 방식이다.

코루틴은 kotlin에서만 쓰이는 것이 아닌 옛날부터 존재해온 개념인데 손쉬운 사용법, 적은 메모리 사용 등 굉장히 사용하기 편리하여 최근 각광받기 시작했다.

그리고 Non-Blocking Programming 방식이기 때문에 작업의 속도도 향상된다.

## Blocking, Non-blocking, Sync, Async 의 차이

비동기(Async) 와 논블로킹(Non-Blocking)을 같은 거라고 착각 할 수 있는데 엄연히 다른 영역이다.

* 블로킹 Blocking

  * A 함수가 B 함수를 호출 할 때, B 함수가 자신의 작업이 종료되기 전까지 A 함수에게 제어권을 돌려주지 않는 것

    (개발팀 직원이 디자인이 필요해 요청한 상태인데 디자인이 넘어오지 않으면 일이 진행 불가)

* 논블로킹 Non-blocking

  * A 함수가 B 함수를 호출 할 때, B 함수가 제어권을 바로 A 함수에게 넘겨주면서, A 함수가 다른 일을 할 수 있도록 하는 것.

    (개발팀 직원이 디자인팀에게 요청 후 저는 다른거 하고 있겟습니다 라고 하는것)

* 동기 Synchronous

  * A 함수가 B 함수를 호출 할 때, B 함수의 결과를 A 함수가 처리하는 것.

    (개발팀 직원이 디자인팀에게 요청 후 완료 여부를 직접 확인하러 가야함)

* 비동기 Asynchronous

  * A 함수가 B 함수를 호출 할 때, B 함수의 결과를 B 함수가 처리하는 것. 

    (개발팀 직원이 디자인팀에게 요청하면 디자인팀 직원이 그럼 제가 알아서 처리 할게요 메일주소(callback 함수명 알림) 주세요 라고 한뒤 끝나면 메일로 보내놓고 알려줌 
(callback))

Coroutine은 이 중 Asynchronous / Non-blocking 에 속한다.

[링크 : Blocking, Non-blocking, Sync, Async 의 차이](https://homoefficio.github.io/2017/02/19/Blocking-NonBlocking-Synchronous-Asynchronous/)

![image](https://user-images.githubusercontent.com/107375981/174955706-1affcf57-216f-4f0d-a3bc-7a693b7d5adc.png)
![image](https://user-images.githubusercontent.com/107375981/174955724-f8f75e3d-ccc2-4e59-9f93-fb8c1e7fa830.png)
![image](https://user-images.githubusercontent.com/107375981/174955754-48241054-926b-4359-bce4-c353c575f829.png)

## Coroutine을 쓰는 이유
코루틴은 동시성 프로그래밍 방식이라고 볼 수 있는데 이걸 병렬성 이라고 착각 할 수 있다.

예를 들어 그림을 그릴때 병렬성은 오른손, 왼손에 각자 펜을 쥐고 양쪽 종이에 동시에 그림을 그리는 방식이라면(Multi Thread)

동시성은 한손에 펜을 쥐고 A 종이와 B 종이를 조금씩 번갈아가며 그림을 그리는 개념이다.

만약 A 그림을 그릴 때 덧칠이 필요하다면 이전에 칠한 물감이 다 마르고 칠을 해야 한다.

Sync / Blocking 으로 처리한다면 A 그림의 물감이 마르는 시간 동안은 할 수 있는게 없어서 손 놓고 바라보고 있어야 한다.

이걸 코루틴으로 처리한다면 A 그림의 물감이 마르는 시간에 B그림을 그릴 수 있고 B그림을 그리다가 잠시 멈추고 다시 A 그림으로 돌아올 수 있다.

이렇게 유도리 있게 일을 처리하는 방식이 코루틴이라고 볼 수 있다.

![image](https://user-images.githubusercontent.com/107375981/174932435-74e1ccf1-0679-4608-989e-8a97b6849257.png)


최근에는 비동기식 프로그래밍 방식을 지향하지만 Java의 AsycTask 같은 Thread로 처리하는 비동기는 속도가 매우 느리고 메모리를 많이 차지한다는 단점이 있었다.
(Multi Thread를 사용하기 때문에(컨텍스트 스위칭) 하나의 Thread에서 작업하는것 보다 느리고 비용도 많이 발생)

# Coroutine 사용
코루틴을 사용하기 위해 접근하는 방법은 두가지가 있다.

코루틴 사용에 필요한 CoroutineScope 와 GlobalScope가 둘다 LifeCycle과 연관되어 있기 때문에 코루틴을 사용할려면 LifeCycle 개념을 잘 알고 있어야 한다.

### GlobalScope

    ※ GlobalScope 내부코드

    public object GlobalScope : CoroutineScope {
        /**
         * Returns [EmptyCoroutineContext].
         */
        override val coroutineContext: CoroutineContext
            get() = EmptyCoroutineContext
    }

GlobalScope는 싱글톤으로 생성되며(위 코드의 object) Application 자체의 LifeCycle을 활용한다.

그래서 잘못 사용하면 Application 자체에 악영향을 줄 수 있기 때문에 자주 사용하는 것은 좋지 않다.

예를 들어 SubActivity에서 GlobalScope를 사용하여 UI를 업데이트 하던 중 SubActivity를 종료하고 MainActivity로 돌아갈 경우 코루틴이 종료 되지 않아 오류가 발생할 수 있다.

보완하기 위해 job을 별도로 생성하고 launch에 생성한 job을 연결해 주어도 불안정하다.

물론 Exception 처리나 close 처리를 잘 해주기만 하면 문제는 없다.

GlobalScope는 생성 시 Dispatcher를 지정하지 않으면 자동으로 Dispatcher.Default 를 지정해 준다.

그리고 GlobalScope 에서 가지고 있는 CoroutineContext는 job 이 없어 자체적인 cancel이 불가능하고 launch 안에 생성한 job을 cancel 하여야 한다.

### CoroutineScope

    ※ CoroutineScope 내부코드

    @Suppress("FunctionName")
    public fun CoroutineScope(context: CoroutineContext): CoroutineScope =
    ContextScope(if (context[Job] != null) context else context + Job())

GlobalScope와는 다르게 함수로 되어있어 호출 시 객체를 생성한다.

코드를 보면 EmptyCoroutineContext를 사용하는 GlobalScope와는 다르게 context에 job이 없으면 자동으로 생성해 주고 있다면 job을 추가해준다.

그래서 GlobalScope와는 다르게 CoroutineScope.cancle이 가능하고 생성 시 Dispatcher를 넘겨 주어야 한다.

### Job
Job이란 Coroutine을 제어하는 작업을 나타내는 인스턴스다.

하나의 Job은 하나의 코루틴을 제어할 수도 있고, 여러개의 코루틴을 제어할 수도 있다.(생성하여 여러 코루틴에 등록)

![image](https://user-images.githubusercontent.com/107375981/174968759-ccbe2b19-141a-47c8-a468-f1cc0d427491.png)

이렇게 6개의 상태로 나누어지게 되는데 코드 작성 중 각 상태를 체크하여 작업이 가능하다.

