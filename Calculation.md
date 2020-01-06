* Calculation (연산)

  * 숫자로는 10진수 형식만 사용 가능.
  * 연산 형
    * int 타입간 연산은 int 형 값을 반환함.
            int = int / int : 5을 2로 나눈 경우, 반환값은 2가 됨
            double = int / int : 5을 2로 나눈 경우, 반환값은 2.5가 아니라 2.0이 됨
    * double 타입간 혹은 int와 double 타입간 연산은 double형 값을 반환함.
            int = int * double : double형 결과를 생성한 뒤, int 값으로 변환하여 저장함
            double = int / double : double형 결과를 생성, 5을 2.0로 나눈 경우, 반환값은 2.5 임
            int = int / double : double형 결과를 생성, 5을 2.0로 나눈 경우, 반환값은 2.5 이지만 int형 변수값에 저장되면서 2로 변경됨.
     * datetime 형은 int형(seconds 값으로 간주하여 처리)과의 +,- 연산만 가능
            datetime = datetime - int  (int - datetime 는 불가능)
            datetime = int + datetime
            datetime += int

     * string 형은 + 만 가능
        string = int.toString() + string
        string = string + double.toString()
  * 연산 에러
        계산할수 없는 타입간 연산을 시도하는 경우, tecINVALID_CALC_TYPE 에러 발생
            예를 들어 amount형과 string형의 변수값을 곱하는 경우, tecINVALID_CALC_TYPE 에러 발생

* 사용가능한 연산자

  * 단항연산자
    * +(양수), -(음수), !(부정)
    * ++i, --i, i++, i-- (전위/후위 증감 연산자)
  * 이항연산자
    * +(덧셈), -(뺄셈), *(곱셈), /(나눗셈), %(정수나머지)
    * <(왼쪽이 작다), <=(왼쪽이 작거나 같다), >(왼쪽이 크다), >=(왼쪽이 크거나 같다)
    * ==(같다), !=(같지않다), &&(AND), ||(OR)
  * 대입연산자
    * = (값 할당), +=(더하기 할당), -=(뺴기 할당), *=(곱하기 할당), /=(나누기 할당)