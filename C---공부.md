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


## 2. 참조
- 선언시 사용되는 접두사 &는 '~을 가리키는 참조' 를 의미
- 참조는 포인터와 비슷한데, 참조하는 것에 접근할 때 접두사 *를 사용하지 않는다는 점이 다름
- 참조는 일단 초기화 된 후에는 다른 객체를 참조 할 수 없음
- 참조는 함수 인자를 지정할때 유용
```
void sort(vector<double>& v);
```
- 참조를 사용함으로써 sort(my_vec)를 호출할 때 my_vec을 복사하지 않음.
- 정렬되는 벡터가 사본이 아닌 my_vec 자체임을 보장
- 인자의 변경을 방지하고, 복사본도 만들고 싶지 않다면 const 참조를 사용
```
double sum(const vector<double>&)
```

- (&, *, [] 등)연산자를 다음과 같이 선언에서 사용하면 선언 연산자(declare operators) 라 함
```
T a[n] //배열
T* p // 포인터
T& r  // 참조
T f(A) // 함수
```




```
A Tour of C++ (second Edition) 책을 보고 공부했습니다.
```