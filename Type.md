* Numbers
  * int
  * double
  * datetime
***
* Characters
  * string `aaa`
***
* Etc.
  * boolean keyword
    * `true` : 1.0 (double type)
    * `false` : 0.0 (double type)
  * datetime literal
    * timespan → 실제로 초(second) 기준으로 한 int 형으로 변환되어 사용
    * 숫자(정수)와 시간 단위사이에 공란(space)없이 붙여서 써야되며, 시간단위 단/복수형도 정확하게 사용. 
      * 예시: 1year, 3years, 1month, 2months, 1week, 2weeks, 1day, 4days, 1hour, 3hours, 1minute, 2minutes, 1second, 5seconds
    * 2개 이상의 시간 단위 사용
      * int timespans = 1hour 10minutes (사용불가)
      * int timespans = 1hour + 10minutes (사용가능)=> timespans의 값: 4200 (초)
      * int timespans = 70minutes (사용가능) => timespans의 값: 4200 (초)