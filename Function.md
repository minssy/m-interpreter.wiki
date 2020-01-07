* function (함수)
  * 구성 (Structure)
    * func/function 키워드로 시작하며, 다음에 반환값, 함수명, 입력 파라미터 들의 순으로 구성
    * 함수 입력/반환값은 void, int, double, string, datetime 형을 사용 가능
      * 배열은 입력 파라미터/반환 값으로 사용 불가
      * 입력 파라미터는 마지막 부터 리터럴의 기본 값 할당으로 초기값 설정이 가능 (함수 호출시 값 할당 생략 가능)
  * 예제
    * func void 함수명 ()
    * function int 함수명 ( double param1, string param2 = "pass" )
    * func string 함수명 ( double param1, int param2 = 5, string param3 = "pass" )

* return 문
  * 함수를 종료하기 위해 사용하며, 아래와 같이 다양한 사용 방법이 있음
    * 함수의 리턴 타입과 일치해야 됨.
  * 사용법
    * 반환 타입이 void인 경우
      * return              // 현재 함수를 종료.
      * return ? 조건식       // 조건을 만족하는 경우, 종료.
    * 반환 타입이 void가 아닌 경우
      * return 값            // 현재 함수를 종료하며 지정된 값을 반환.
      * return 값 ? 조건식    // 조건을 만족하는 경우, 함수를 종료하며 지정된 값을 반환.

***
* Built-in function
  * 기본 함수  
    * exit ( 메세지 값1, 메세지 값2, ... )
      * 프로그램의 실행 종료. 메세지 값을 사용자에게 남김. 
      * 직전까지 작업한 내용 및 메모리 값을 저장함
    * require ( 조건식 )
      * 조건 불만족시, tecCONTRACT_REQUIRE_FAIL 예외를 발생하며 실행 종료.
    * log ("메세지1", "메세지2", ...)
      * 메세지를 log 메모리 저장했다가 실행 종료시, 사용자에게 남김.
    * toArray (var_array[index], var1, var2, var3, ...)
      * var_array의 index 부터 시작하여, varX의 변수 값들을 var_array안에 하나씩 값을 할당함.
      * 예) toArray(mylist[3], rAddreaa3, rAddress4)
        * mylist[3]에는 변수 rAddress3의 값이 저장되며, mylist[4]에는 변수 rAddress4의 값이 저장됨.
  * math 함수
    * double math.ceil(double a) : a를 가장가까운 정수값으로 올림
    * double math.floor(double a) : a를 가장가까운 정수값으로 내림
    * double math.round(double a) : a를 반올림함
    * double math.abs(double a) : 절대값
    * double math.pow(double a, double b) : a의 b 제곱값 (a^b)
    * double math.sqrt(double a) : a의 제곱근(루트값)

 