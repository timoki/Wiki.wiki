# Enum Class

Enum Class는 싱글톤 패턴을 따르는 클래스로 상속이 불가능한 클래스이다.

Class 안에 정의한 각자의 상수는 고유한 값을 설정할 수 있고 상속이 불가능하기 때문에 상수의 값을 바꾸지 못한다.(서브클래스 생성 불가)

값이 변경되지 않기 때문에 변하지 않는 고유한 값으로 비교를 할 경우에 많이 사용된다.

# Sealed Class

Kotlin에서 제공되는 Class로 자기 자신이 추상클래스이다.

Enum Class와 비슷해 보이지만 추상클래스 이기 때문에 서브클래스를 생성할 수 있고 상태값을 유동적으로 변경 가능하여 Enum Class 보다 더 자유롭게 사용이 가능하다.

[링크 : Sealed Class 알아보기](https://velog.io/@haero_kim/Kotlin-Sealed-Class-%EC%95%8C%EC%95%84%EB%B3%B4%EA%B8%B0)