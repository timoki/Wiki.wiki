# CoroutineScope
CoroutineScope는 코루틴이 활동할 수 있는 범위 정도의 개념이다.

쉽게 말하면 해당 코루틴이 Activity, Fragment 등에서 사용되는지, ViewModel에서 사용되는지 등을 지정하는 것이라고 보면 된다.

CoroutineScope는 CoroutineContext를 포함하고 있다.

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

### MainScope
기본 CoroutineScope() 에 Dispatcher.Main이 자동으로 지정되어 있는 스코프이다.

UI 작업을 할 때 사용한다.

### viewmodelScope

    ※ viewmodelScope 내부코드

    public val ViewModel.viewModelScope: CoroutineScope
        get() {
            val scope: CoroutineScope? = this.getTag(JOB_KEY)
            if (scope != null) {
                return scope
            }
            return setTagIfAbsent(
                JOB_KEY,
                CloseableCoroutineScope(SupervisorJob() + Dispatchers.Main.immediate)
         )
    }

CoroutineScope를 상속받는 ViewModel 제공 Scope다

ViewModel의 생명주기를 따라간다.

### LifecycleScope
Activity, Fragment의 생명주기를 따라가는 스코프이다.

생명주기별로 콜백이 다르게 온다.

### CoroutineScope()

    ※ CoroutineScope 내부코드

    @Suppress("FunctionName")
    public fun CoroutineScope(context: CoroutineContext): CoroutineScope =
    ContextScope(if (context[Job] != null) context else context + Job())

CoroutineScope Interface를 확장하는 함수이다.

GlobalScope와는 다르게 함수로 되어있어 호출 시 객체를 생성한다.

코드를 보면 EmptyCoroutineContext를 사용하는 GlobalScope와는 다르게 context에 job이 없으면 자동으로 생성해 주고 있다면 job을 추가해준다.

그래서 GlobalScope와는 다르게 CoroutineScope.cancle이 가능하고 생성 시 Dispatcher가 없다면 자동으로 Dispatcher.Main을 지정해준다.


# launch, async
CoroutineScope에는 작업 방식을 지정하는 확장함수가 있다.

### launch
결과를 반환하지 않고 Job을 반환하는 확장 함수이다.

`launch {`

`   your code....`

`}`

위 방식대로 사용하며 비동기식으로 코드가 진행된다.

### async
이 함수를 실행하면 다른 작업을 일시중지 후 코드를 실행하며 결과가 나오면 Deferred<T> 로 결과를 반환한다.

다른 작업을 중단하는 특성 때문에 suspend 함수 안에서만 실행 할 수 있다.

`async{`

`   your code....`

`}`

위 방식대로 코드를 작성 후 await() 함수를 통해 해당 async를 실행한다.