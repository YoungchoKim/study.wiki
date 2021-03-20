## 1. 상수

consetexpr: "컴파일 시간에 평가함"의 의미로, 주로 해당 데이터를 상수로 지정해 읽기 전용 메모리에 저장하거나 성능상의 목적으로 사용


```
constexpr int dmv = 17;
int var = 17;
const double sqv = sqrt(var);  // sqv 는 상수로 실행시간에 계산 될 수 있음.

double sum(const vector<double>&) // sum은 인자를 변경하지 않음.

vector<double> v (1.2, 3.4, 4.5)
const double s1 = sum(v)  // OK: sum(v)를 실행 시간에 평가
constexpr double s2 = sum(v)  // 에러: sum(v) 는 상수표현식이아님 ( 컴파일 시간에 알 수 없음)

```

```
constexpr double square(double x) { return x*x; }

constexpr double max1 = 1.4*square(17);  // OK
constexpr double max2 = 1.4*square(var)  // 에러: var는 상수 표현식이 아님
const double max3 = 1.4*square(var);  // OK, 실행 시간에 평가 가능

```
- constexpr이 요구 되지 않는 곳에서는 constexpr 함수에 상수가 아닌 표현식을 인자로 사용하는 것을 허용.
- 같은 함수를 constexpr 버전과 아닌 버전으로 두번 정의할 필요는 없음.
- constexpr 함수로 정의하려면 인자로 전달된 정보만을 사용하는게 좋고, 지역변수가 아닌 전역변수를 변경 할수 없다.


