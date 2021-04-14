AOP 관점지향 프로그래밍

-Target : 어떤 대상에 부가기능을 부여할 것인가

- Advice : 어떤부가기능(before, afterReturning afterThrowing, after, around

- Join Point : 어디에 적용할 것인가 메서드,필드,객체,생성자 등

-Point cut : 실제 advice가 적용될 지점, Spring AOP에서는 advice가 적용될 메서드를 선정


aop 구현하는 방법


- 컴파일  :         java -> class
- 클래스 로드시:  j.class->메모리상에 올릴때 
- 프록시패턴 