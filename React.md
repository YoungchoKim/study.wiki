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

