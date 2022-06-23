# Dependency란?
번역을 하면 의존성 이라는 뜻이다.

이 의존성은 프로그래밍에서 굉장히 중요한 요소이다.

    class Timoky() {
        fun iAmTimoky(){}
    }

    class DependentClass() {
        val timoky = Timoky()

        fun beDependent(){
            timoky.iAmTimoky()
        }
    }

위 코드를 보면 Timoky 클래스와 DependentClass 클래스는 다른 클래스이지만 DependentClass 클래스에서 Timoky 객체를 생성하고 함수를 사용한다.

이제 DependentClass 클래스 입장에서는 Timoky 클래스 내용이 변경되거나 사라지면 제대로 동작을 못하게 된다.

이런 관계를 의존한다고 한다.(단순히 다른 클래스를 참조한다는 개념이 아닌 다른 클래스의 기능이 자신 클래스에게 굉장히 중요한 존재가 된 경우라고 이해하면 된다.)

이런 형식은 프로그래밍을 시작하면 누구나 사용하게 되는 형식인데 이런 간단한 형식이 아닌 정말 복잡한 의존관계가 형성되면 코드를 수정할 때 의존하고 있는 다른 모든 코드를 수정하여야 한다.

그래서 나오게 된게 Dependency Injection(의존성 주입, DI) 패턴이다.

# Dependency Injection
Dependency Injection 패턴은 의존성을 줄이거나 없앨 수 있게 설계하는 디자인패턴이다.

    interface FastFoodStoreTask {
        fun makeHamburger()
    }

    class BurgerKingTask : FastFoodStoreTask {
        override fun makeHamburger() { // 와퍼 만드는 코드... }
    }

    class McDonaldsTask : FastFoodStoreTask {
        override fun makeHamburger() { // 빅맥 만드는 코드... }
    }

    class PartTimer(task: FastFoodStoreTask) {
        private var task: FastFoodStoreTask

            init {
                this.task = task
            }

            fun changeTask(newTask: FastFoodStoreTask) {
                this.task = newTask
            }

            fun work() {
                task.makeHamburger()
            }
        }

        fun main(args: Array<String>) {
            // 버거킹 알바생 객체를 만드는 코드
            val partTimer = PartTimer(BurgerKingTask())

            // 맥도날드 알바생으로 직종 변경한 알바생
            partTimer.changeTask(McDonaldsTask())
        }
    
위 코드처럼 인터페이스를 통해 외부에서 정리 후 사용할 경우 의존성이 굉장히 많이 줄어들게 된다.

이렇게 의존성 주입을 활용하게 되면 자신이 객체에 직접 접근하는게 아닌 주입받게 되는 형식으로 코드를 작성할 수 있다.

사실 이론적으로 이렇게 설명을 해도 실전에서 완벽하게 쓰기에는 힘들다.

그래서 DI를 가능하게 해주는 외부 라이브러리를 많이 쓰는데 대표적으로 Dagger, Koin, Hilt 가 있다.

[링크 : 안드로이드 DI](https://salix97.tistory.com/264)
