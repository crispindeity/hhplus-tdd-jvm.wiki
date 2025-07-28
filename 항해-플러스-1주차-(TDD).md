⚓️ 항해 플러스 백엔드 9️⃣기 과정을 진행하면서 배우고 학습한 내용을 간략하게 정리한 Wiki 문서 입니다.

## 학습 내용

### 사전 스터디
- 항해 플러스 본과정 시작 전 사전 스터디를 약 한 달간 진행 간단한 요구사항을 갖는 `Spring Boot` 프로젝트 개발
- [사전 스터디 Repo](https://github.com/crispin-lab/pre-study-framework)

### 본 과정(1주차) 목표
- **테스트 가능한 코드와 테스트 코드 작성에 집중하며, TDD 기반 요구사항 기능 개발**
- TDD, Testable Code, Test Code 에 대한 학습을 진행합니다.
- 기초 학습자료로 부족한 부분을 학습합니다.
- 주어진 과제를 분석하고 TDD 기반으로 개발을 진행합니다.

### 멘토링 내용

1. 유닛(단위) 테스트가 잘 작성 되어 있다면 통합 테스트는 필요가 없는걸까요?
- 통합 테스트는 단위 테스트로 검증하기 어려운 영역을 검증하기 위한 테스트라고 생각됩니다. 모든 기능에 대한 통합 테스트는 생산성 관점에서 조금은 불필요하다 생각됩니다.
2. fake 객체 사용에 대한 궁금증 fake 객체와 mock 의 사용은 각각 장단점이 있는것 같은데 저는 fake 를 좀 더 선호합니다. 이걸 어떻게 결정해야할까요?
- mock 사용에 대한 대부분의 단점들은 mock 사용에 대한 숙련도가 낮아서 발생하는것 같습니다. 생산성 측면에서 mock 을 사용하는게 좀 더 좋다고 생각됩니다.
3. 서비스 레이어의 에 대한 인터페이스 사용 질문
- 요즘 추세는 서비스를 인터페이스로 추상화 하지 않기 때문에 굳이 사용할 필요는 없을것 같다는 생각입니다.
4. kotest 사용에 대한 질문(의존성 주입등 불편한점이 있어 사용이 조금 꺼려지는데 혹시 사용하고 계신가요?)
- 통합 테스트에서는 사용하고 있지 않고, 단위 테스트 정도에서 사용하고 있습니다.

### 1주차 과정을 통해 내가 얻은 내용

1. 너무 과한 추상화는 피하자, 이유 없이 추상화하고 인터페이스를 사용하는건 좋지 않은것 같다.
- 사실 이부분은 아직 확신이 들진 않는다, 좀 더 경험이 필요한 부분이라 생각된다.
2. 도메인 클래스 테스트
- 이번 과제에서 `fail` 을 받게 된 가장 큰 이유, 서비스 테스트를 작성하고 검증하기 때문에 굳이 도메인 클래스에 대한 테스트가 필요한지
지금까지 단 한번도 생각하지 못했는데, 이걸 왜 지금까지 테스트하지 않고 있었는지 의문이 많이 드는 순간이였다.
```kotlin
data class UserPoint(
    val id: Long,
    val point: Long,
    val updateMillis: Long
) {
    companion object {
        private const val USER_POINT_LIMIT = 1_000_000
        private const val SINGLE_CHARGE_LIMIT = 100_000
    }

    fun pointCharge(amount: Long): UserPoint {
        verifyPointsCharge(amount)
        return this.copy(
            point = point + amount,
            updateMillis = System.currentTimeMillis()
        )
    }

    fun pointUse(amount: Long): UserPoint {
        verifyPointUse(amount)
        return this.copy(
            point = point - amount,
            updateMillis = System.currentTimeMillis()
        )
    }

    private fun verifyPointsCharge(amount: Long) {
        if (amount > 0 &&
            amount <= SINGLE_CHARGE_LIMIT &&
            this.point + amount <= USER_POINT_LIMIT
        ) {
            return
        }
        throw CustomException(
            codeInterface = ErrorCode.POINTS_CHARGE_VERIFY_FAIL,
            additionalMessage = "requestPoint: $amount, currentPoint: ${this.point}"
        )
    }

    private fun verifyPointUse(amount: Long) {
        if (amount >= 0 && this.point - amount >= 0) {
            return
        }
        throw CustomException(
            codeInterface = ErrorCode.POINTS_USE_VERIFY_FAIL,
            additionalMessage = "requestPoint: $amount, currentPoint: ${this.point}"
        )
    }
}
```
나름 관심사를 분리하기 위해 point 충전, 차감 관련 로직을 Point 도메인 클래스 내부로 옮겨 놓고선 막상 테스트는 작성하지 않았다.
PointService 를 구현하면서 TDD 를 통해 테스트를 작성하고 로직을 구현했는데, 그 과정중에 충전, 차감 로직을 도메인 클래스 내부로 옮겼는데 이게 별도의 테스트가 추가로 필요한지 생각하지 못했다. 피드백에 담겨 있듯이 클래스의 책임을 부여하고 검증하는 과정에서 검증 과정이 빠지고 말았던..

### 관련 포스팅

- [(Test) TDD, 단위 테스트, 통합 테스트](https://crispindeity.github.io/posts/(Test)-TDD,-%EB%8B%A8%EC%9C%84-%ED%85%8C%EC%8A%A4%ED%8A%B8,-%ED%86%B5%ED%95%A9-%ED%85%8C%EC%8A%A4%ED%8A%B8/)

#### Repo

- [1주차 과제 Repo](https://github.com/crispindeity/hhplus-tdd-jvm)
- [1주차 과제 RP](https://github.com/crispindeity/hhplus-tdd-jvm/pull/1)
- [1주자 과제 피드백 반영 PR](https://github.com/crispindeity/hhplus-tdd-jvm/pull/2)

## 과제

### 피드백

> - 정책을 잘 정의하고, 4가지 기능에 대한 구현이 잘 작성되었는지 : O
> - 4가지 기본 기능에 대한 테스트가 잘 작성되었는지 : X(구현과 테스트가 되어있으나, 모든 구현 클래스는 책임을 갖고 그에 따른 검증을 클래스 단위로 해야합니다. 
UserPoint 클래스의 책임 검증을 UserPointTest가 아닌 PointServiceTest에서 처리하고 있는데 TDD 및 단위테스트의 가장 중요한 원칙인 클래스의 책임을 검증하는 것이 핵심입니다.)
> - 코드의 완성도가 높고 클래스 단위의 설계가 잘 분리되어 있습니다. 현업에서 잘 배우신 것 같습니다. 다만, 클래스의 책임을 부여하고 검증하는 것을 지속하는 TDD의 원칙을 준수하며 설계를 진행하지 않은 코드로 보입니다.
> - 언급을 할까 했는데, 계층 사이 인터페이스도 저는 반드시 필요하다고 생각하지는 않습니다. 나아가, 각 인터페이스와 구현체의 패키지 구조를 단순화하면 좋겠습니다.
> - 인터페이스 사용은 다수의 구현체가 동적으로 활용되지 않는다면 활용도가 떨어진다고 생각합니다.
> - 테스트 코드는 작성하기 쉽고 실행하기 쉬워야 지속 가능합니다. 통합테스트의 범위도 적절하게 분리하는 것이 좋습니다. 시스템 안정성 100%는 테스트 코드를 통해 이룰 수는 없습니다.

### 결과

- `fail`

### 피드백 이후

- 나름 가장 자신있던 부분에 대한 과제에서 `fail` 을 받게 되어 심적으로 상심이 매우 컸다.(심지어 1주차..) 그 만큼 내가 많이 자만하고 있었던것 같다. 이번 기회를 통해 혼자서는 스스로 절때 깨닫지 못할 내용들을 깨달을수 있게 되어 매우 만족스러웠다.
- 통합 테스트에 대한 생각, 인터페이스 사용, fake 객체 등등 현업이든 개인 프로젝트든 나만의 생각을 갖고 있던 부분에 대해 시야가 많이 넓어진것 같다는 느낌이 들었다.
(코드 한줄을 작성 하더라도 뒷받침할 수 있는 근거와 이유가 필요하다.)

## 참고하면 좋은 글

- https://techblog.woowahan.com/2613/
- http://cloudrain21.com/test-driven-development
- https://toss.tech/article/test-strategy-server
- https://martinfowler.com/articles/mocksArentStubs.html
- https://www.youtube.com/watch?v=bIeqAlmNRrA
- https://www.youtube.com/watch?v=YdtknE_yPk4
- https://www.youtube.com/watch?v=affikK1obXw
- https://www.youtube.com/watch?v=ASSp38BguWI

## 2주차

- [항해 플러스 2주차 (설계)](https://github.com/crispindeity/hhplus-server-jvm/wiki/%ED%95%AD%ED%95%B4-%ED%94%8C%EB%9F%AC%EC%8A%A4-2%EC%A3%BC%EC%B0%A8-(%EC%84%A4%EA%B3%84))