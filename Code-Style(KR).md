## 개요

코딩 가이드는 다수의 개발자들이 상호간의 소스코드에 대한 가독성 및 이해도를 높이고, 해당 표준에 따라 개발함으로써 프로젝트 품질의 일관성을 유지하여 프로젝트 완료 이후의 원활한 시스템 유지보수를 지원할 수 있도록 하는데 있다. 마치 한 사람이 코딩 한 것 같은 코드가 제일 좋은 팀 코드라고 개인적으로 생각한다.

## 기본 가이드

기본적으로 SonarLint 라는 포맷터로 코드 포맷을 맞춥니다. IntelliJ 에서는 플러그인 형태로 제공되고 있으며, 이는 소냐큐브 에서 자바룰(https://rules.sonarsource.com/java) 토대로 포맷을 정리해줍니다(이는 소나큐브를 설치해서 코드를 확인하는것과 거의 동일합니다). 일부 불필요한 포맷에 대해서 warning을 생성하기도 하지만 대 부분 해당 룰 기반으로 코딩을 하도록 합니다.

기본 사용법 및 설명은 아래 링크 페이지를 참고 부탁드립니다.
- https://www.sonarlint.org/intellij/
- https://www.sonarlint.org/eclipse/
- https://www.sonarlint.org/vscode/

## dss 프로젝트 코딩 스타일

### 포맷

1. 파일 인코딩
    - UTF-8
2. 들여쓰기
    - tab
3. 중괄호
    - K&R 스타일 사용
        ``` java
        int age = 10;
        if (age > 10) {
            for (int i = 0; i < 10; i++) {
                age++;
            }
        }
        ```
    - 짧은 코드라도 중괄호를 생략하지 않음
        ``` java
        int age = 18;
        if (age <= 10) {
            return;
        }
        ```
4. 일반 클래스 맴버 정렬 순서

    - 클래스 포맷
        ``` java
        class Foo {
            // blank line           ....(1)
            // static fields        ....(2)
            // static initializer   ....(3)
            // static methods       ....(4)
            // instance fields      ....(5)
            // constructors         ....(6)
            // instance methods     ....(7)
            // static inner class   ....(8)
            // inner class          ....(9)
        }
        ```
    	- 클래스를 정의할 때 공백 라인을 둔다. (1)
    	- 정적 변수(2) > 정적 함수(3) > 변수(4) > 생성자(5) > 함수(6) > 정적 내부 클래스(7) > 내부 클래스(8) 순서로 정렬한다.

    - 클래스 필드와 함수
        ``` java
        public class Test {
            // blank line ...(1)
            public static final String DEFAULT_NAME = "KEBRON";  // static variables
            private static final int MAX_NUM = 100;

            private final String name; // variables

            // constructors
            public Test(String name) {
                this.name = name;
            }

            // methods
            public void do() {
                doItPrivate();
            }

            private void doItPrivate() {
                // do sth
            }
        }
        ```
        - 변수 사이에 공백 라인을 두지 않는다.
        - 각 영역과 함수 사이는 공백 라인을 둔다.

5. 예외 케이스
    - implements Serializable 클래스
        ``` java
        public class Object implements Serializable {
            private static final long serialVersionUID = 6373259023479826730L; // no blank line.
            private final Logger logger = LoggerFactory.getLogger(Object.class);
            ... skip
        }
        ```
        - 클래스와 serialVersionUID 변수 사이에 공백 라인(1) 이 없다.
        - 만약 Logger가 있다면 SericalVersionUID 밑에 작성한다.

    - logger 변수는 최상단에 위치한다.
        ```java
        public class ObjectWithLogger {
            //blank line ...(1)
            private final Logger logger = LoggerFactory.getLogger(ObjectWithLogger.class);
            private static final AtomicInteger handlerIndex = new AtomicInteger(0);
            ...skip
        }
        ```


### 네이밍

1. 클래스 및 인터페이스 명
    - 파스칼 표기법
        ``` java
        public class TestObject {
            // ~~~
        }
    	```
2. 패키지명
    - 소문자만 사용
    - 명사만 사용
    - 복합 단어 사용하지 않음
    - 숫자 사용하지 않음
3. 맴버 변수, 함수 등
    - 카멜 표기법
    - 상수등은 대문자를 활용한 스네이크 표기법(단, logger 는 예외)
        ``` java
        public class Apple {

            private final Logger log = LoggerFactory.getLogger(Apple.class);
            private static final int MAX_NUM = 100;
            private int numberCount;
        }
        ```