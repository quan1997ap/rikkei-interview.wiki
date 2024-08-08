https://niithanoi.edu.vn/43-cau-hoi-javascript-nang-cao.html

## Câu hỏi 1: Hoisting trong Javascript xảy ra như thế nào?
```
function sayHi() {
  console.log(name);
  console.log(age);
  var name = "Lydia";
  let age = 21;
}

sayHi();
```

A: Lydia and undefined \
B: Lydia and ReferenceError \
C: ReferenceError and 21 \
D: undefined and ReferenceError



## Câu hỏi 2: Vòng lặp sử dụng var hoặc let trong Javascript có gì khác nhau?

```
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 1);
}

for (let i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 1);
}

```

A: 0 1 2 and 0 1 2 \
B: 0 1 2 and 3 3 3 \
C: 3 3 3 and 0 1 2



## Câu hỏi 3: Chuyển đổi số bằng toán tử +, tính chất truthy value
```
+true;
!"ICT Hà Nội";
```

A: 1 and false \
B: false and NaN \
C: false and false


## Câu 4: Sự khác nhau khi sử dụng dấu ngoặc [ ] và toán tử dot để truy cập Object là gì?
```
const bird = {
  size: "small"
};

const mouse = {
  name: "Mickey",
  small: true
};
```

A: mouse.bird.size không hợp lệ \
B: mouse[bird.size] không hợp lệ \
C: mouse[bird["size"]] không hợp lệ \
D: Tất cả đều hợp lệ


## Câu hỏi 5: Tương tác bằng tham chiếu trong Javascript là thế nào?
```
let c = { greeting: "Hey!" };
let d;

d = c;
c.greeting = "Hello";
console.log(d.greeting);
```

A: Hello \
B: Hey \
C: undefined \
D: ReferenceError \
E: TypeError


## Câu hỏi 6: Toán tử == và === trong Javascript khác nhau như thế nào?
```
let a = 3;
let b = new Number(3);
let c = 3;

console.log(a == b);
console.log(a === b);
console.log(b === c);
```

A: true false true \
B: false false true \
C: true false false \
D: false true true

## Câu hỏi 7: Cộng 1 số với một chuỗi thì ra kết quả gì? 
```
function sum(a, b) {
  return a + b;
}

sum(1, "2");
```

A: NaN \ 
B: TypeError \
C: "12" \
D: 3 \


## Câu hỏi 9: Hiểu thêm một chút về toán tử Spread hay còn gọi là toán tử ...
```
function getAge(...args) {
  console.log(typeof args);
}

getAge(21);
```

A: "number" \
B: "array" \
C: "object" \
D: "NaN"

**Đáp án: C**



## Câu hỏi 11: Tìm hiểu một chút về stack trong Javascript.
```
const foo = () => console.log("First");
const bar = () => setTimeout(() => console.log("Second"));
const baz = () => console.log("Third");

bar();
foo();
baz();
```

A: First Second Third \
B: First Third Second \
C: Second First Third \
D: Second Third First

**Đáp án: B**


## Câu hỏi 12: Envet.target gì xảy ra khi click vào button?
```
<div onclick="console.log('div')">
  <p onclick="console.log('p')">
    Click here!
  </p>
</div>
```


A: p div \
B: div p \
C: p \
D: div

**Đáp án: A**


## Câu hỏi 13: Slice  vs Splice?

```
let a = [1,2,3,4,5,6,7,8]; 
console.log(a.slice(1,3));


let b = [1,2,3,4,5,6,7,8]; 
console.log(b.splice(1,3), b);
