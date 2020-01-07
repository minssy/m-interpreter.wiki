* Statement 종류
  * if, for, foreach, while이 있음.

*특징
  * 조건식 안에서 변수 선언 불가능. (for, foreach 사용시 주의)
  * 중괄호 생략 불가 (if 문 등에서 주의)
  * break/continue/return을 통해, 흐름 제어가 가능

***
* if 문
    * if, eles if, else와 같은 형식으로 사용
  
> if (a == 1) {  
>     y = 1  
> }  
> else if (a + b > 2) {  
>     y = 2  
> }  
> else {  
>     y = 3  
> }  

***
* for 문
  * 구조 (structure)
    * for (초기값 할당식; 조건식; 변화계산식)
    * 조건식과 변화계산식은 생략 가능
  * 조건문 안에서 변수 선언 불가
    * for ( int n=6; ...) { ... } --> int 선언때문에 에러 발생
  * Loop scope 변수 적용 불가능 (loop 내부에서 선언된 변수도 loop가 끝난 후, 현재 함수 내에서 사용 가능)
  
> int n, sum=3  
> for (n = 1; n < 4; ++n ) {  
>     sum = sum + n  
> }  
  * code 실행 결과
    * n의 초깃값: 1
    * n의 종료값: 3
    * n의 변화량: 1
  * for문이 끝난후
    * sum의 값: 9
    * n의 값: 4

***
* foreach 문
  * 구조 (structure)
    * foreach (값을 할당 받을 변수 : 배열)
  * 변수 선언 불가
    * Loop scope 변수 적용 불가능 (loop 내부에서 선언된 변수도 loop가 끝난 후, 현재 함수 내에서 사용 가능)
    * foreach ( int n : nlist ) { ... } --> int 선언때문에 에러 발생
  
> int nlist[3]  
> nlist[0] = 7  
> nlist[2] = 5  
> int n, sum=3  
> foreach ( n : nlist ) {  
>     sum = sum + n  
> }  

* foreach문이 끝난후
  * sum의 값: 15
  * n의 값: 5

***
* while 문
  * while (1) {  Loop body  } 형식과 같이 조건식이 1일 경우는 무한 루프임.
    * 1은 true와 같기 때문 (0 = false)
  
> int x = 3  
> int y = 2  
> while (x < 10) {  
>     y += x  
>     x = x + 1  
> }  

***
* break/continue 문
  * 사용법
    * break          // 현재 반복문(loop)를 종료.
    * break ? 조건식     // 조건을 만족하는 경우 현재 반목문(loop)를 종료.
    * continue         // 현재 반복문 실행 중 현재 반복 실행의 끝으로 이동. (현재 반복 상태를 skip하고, 다음 상태를 실행)
    * continue ? 조건식  // 조건을 만족하는 경우 현재 반복문(loop) 실행 중 현재 반복 실행의 끝으로 이동.
  
> int n, sum=0  
> for (n = 1; n < 5; n++ ) {  
>     sum = sum + n  
>     break ? n == 3  
> }  
* for문이 끝난후
  * sum의 값: 6 (1+2+3)  
  * n의 값: 3  

> int n, sum=0  
> for (n = 1; n < 5; n++ ) {  
>     continue ? n == 3  
>     sum = sum + n  
> }  
* for문이 끝난후
  * sum의 값: 12 (1+2+4)  
  * n의 값: 5  
*** 
* throw 문
  * 예외를 발생 시킴
