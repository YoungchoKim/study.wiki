## ES6의 const 와 let

- const는 ES6 문법에서 새로 도입, 한번 지정하고 나면 변경이 불가능한 상수를 선언할때 사용
- let은 동적인 값을 담을 수 있는 변수를 선언할때 사용

```
- ES6 이전엔 var를 사용했었는데, var의 scope 단위는 함수
myFunction
ƒ myFunction() {
    var a = "hello";
    if(true) {
        var a = "bye";
        console.log(a);
    }
    console.log(a);
}

bye
bye
```
- if문 밖에서 var값을 hello로 선언하고, if문 내부에서 bye로 설정
- if문 내부에서 선언했음에도 if문 밖에서 a를 조회하면 변경된 값이 나옴

- let과 const는 scope단위가 함수 단위가 아니라 블록 단위이므로, if문 내부에서 선언한 a갓은 if문 밖의 값을 변경하지 않음.
```
function myFunction() {
    let a = "hello";
    if(true) {
        let a = "bye";
        console.log(a);
    }
    console.log(a);
}

bye
hello
```

- ES6문법에서 var를 사용할 일은 없음.

## JSX에서 if문 대신 조건부 연산자 사용
- JSX에서는 if문 사용이 안됨
- 삼항연산자 사용 가능
```
import React from 'react'

function App() {
  const name = '리액트'
  return (
    <>
    {name == '리액트' ? (<h1>리액트 입니다.</h1>) : <h1>리액트가 아닙니다.</h1>}
    </>
  );
}

export default App;

```

## AND 연산자(&&)를 사용한 조건부 렌더링
- 삼항 연산자로 false인 경우 null을 리턴해주면 가능하지만, &&로 더 깔끔하게 표현 가능
- 리액트에서 false를 렌더링할 때에는 null과 마찬가지로 아무것도 나타나지 않기 때문
```
import React from 'react'

function App() {
  const name = '리액트'
  return (
    <>
    {name === '리액트'  && 
    (<h1>리액트 입니다.</h1>)}
    </>
  );
}

export default App;

```
## undefined 렌더링하지 않기
- 리액트 컴포넌트에서는 함수에서 undefined만 반환하여 렌더링하는 상황을 만들면 안됨.
```
import React from 'react'

function App() {
  const name = undefined;
  return name;
}

export default App;

```
```
Error: App(...): Nothing was returned from render. This usually means a return statement is missing. Or, to render nothing, return null.
```
- 위와 같은 에러가 발생
- 어떤 값이 undefined라면 아래처럼 OR연산자를 이용하여 undefined일 경우의 값을 지정할 수 있음 (or결과는 true가 나올텐데.. 그냥 string이 리턴되는구나...)
```
import React from 'react'

function App() {
  const name = undefined;
  return name || 'undefined 입니다.';
}

```
```
undefined 입니다.
```

- 아래처럼 JSX 내부에서 undefined가 이용되는거면 괜츈
```
import React from 'react'

function App() {
  const name = undefined;
  return <> <h1>{name}</h1> </>
}

export default App;


```

- 위처럼 작성하면 아무것도 나오지 않음.
- name이 undefined일 경우 default 값을 넣고싶으면 {name || '리액트'} 형태로 작성 가능

## 인라인 스타일링
- DOM 요소에 스타일을 적용할 때는 문자열 형태로 넣는 것이 아니라 객체 형태로 넣어줘야함
- 스타일 이름은 카멜 표기법으로 작성
- style객체를 미리 선언해도 되고 바로 style을 지정해줘도 됨
```
import React from 'react'

function App() {
  const name = '리액트';
  const style = {
    backgroundColor: 'black',
    color: 'aqua',
    fontSize: '48px',
    fontWeight: 'bold',
    padding: 16
  }
  return <div style={style}> <h1>{name}</h1> </div>
}

export default App;
```
```
import React from 'react'

function App() {
  const name = '리액트';
  return <div style={{
    backgroundColor: 'black',
    color: 'aqua',
    fontSize: '48px',
    fontWeight: 'bold',
    padding: 16
  }}> <h1>{name}</h1> </div>
}

export default App;
```

## class 대신 className
- html에서 css 클래스를 사용할 때는 <div class="myclass"</div> 와 같이 class속성을 사용하지만
- JSX에서는 class가 아닌 className으로 설정해줘야함



