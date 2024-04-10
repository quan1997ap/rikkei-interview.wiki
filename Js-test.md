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

**Đáp án: D**
Bên trong Function này, trước tiên chúng ta khai báo biến name bằng từ khóa var. Điều này có nghĩa là hoisting đã xảy ra (không gian bộ nhớ được thiết lập trong giai đoạn tạo, nhưng chưa thực hiện phép gán giá trị) với giá trị mặc định là undefined, tiếp sau đó chúng ta mới thực sự định nghĩa biến name.

Trước khi cố gắng log biến name thì chúng ta chưa hề định nghĩa biến name nào, vì hoisting xảy ra và biến name giữ giá trị là undefined.

Các biến với từ khóa let (và const) cũng được hoisting, nhưng không giống như từ khóa var, chúng không thể truy cập trước khi chúng thực sự được khởi tạo.

Đây được gọi là "Vùng chết tạm thời". Do đó, khi cố gắng truy cập các biến này trước khi được khai báo. Javascript sẽ ném ra ReferenceError.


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

**Đáp án: C**
Bởi vì hàng đợi sự kiện trong JavaScript, hàm callback setTimeout() được gọi sau khi vòng lặp được thực thi.

Và do biến i trong vòng lặp đầu tiên được khai báo bằng từ khóa var, nên giá trị này là toàn cục.
Trong vòng lặp, chúng ta đã tăng giá trị của i lên 1 lần, bằng cách sử dụng toán tử ++. Vào thời điểm hàm callback setTimeout() được gọi, i đã có giá trị bằng 3 ở trong vòng lặp for đầu tiên.

Trong vòng lặp for thứ hai, biến i được khai báo bằng từ khóa let: Biến được khai báo với từ khóa let (và const) có phạm vi dạng block hay còn gọi là block-scoped (Phạm vi trong dấu ngoặc { }).


## Câu hỏi 3: Chuyển đổi số bằng toán tử +, tính chất truthy value
```
+true;
!"ICT Hà Nội";
```

A: 1 and false \
B: false and NaN \
C: false and false

**Đáp án: A**
Toán tử + ở đây đã chuyển đổi một toán hạng thành một số. true là 1 và false là 0.


Do trong Javascript thì chỉ có:


Kiểu Boolean có falsy value là false \
Kiểu Number có falsy value là 0 và NaN \
Kiểu String có falsy value là '' \
Kiểu null là có falsy value null \
Kiểu undefined có falsy value là undefined \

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

**Đáp án: A**

Trong JavaScript, tất cả các object key là chuỗi (trừ khi đó là Symbol). Mặc dù chúng ta có thể không gõ chúng dưới dạng chuỗi, chúng luôn được chuyển đổi thành chuỗi.

JavaScript thông dịch (hoặc unboxes) các statement. Khi chúng ta sử dụng ký hiệu ngoặc vuông, nó sẽ thấy dấu ngoặc vuông mở đầu tiên [ và tiếp tục cho đến khi tìm thấy dấu đóng ]. Sau đó, nó sẽ đánh giá statement.

Đối với mouse[bird.size]: Đầu tiên nó sẽ đánh giá bird.size, có giá trị là "small". Do đó mouse["small"] sẽ trả về giá trị true.

Tuy nhiên, đối với việc sử dụng dấu chấm . thì hành động này lại không xảy ra. Object mouse không có key nào gọi là bird , điều này có nghĩa là mouse.bird sẽ trả về undefined .

Sau đó, chúng ta gọi đến size cũng bằng cách sử dụng toán tử dot . là: mouse.bird.size. Từ mouse.bird đã là undefined thì chúng ta đang thực sự gọi là undefined.size 

Dẫn tới, điều này là không hợp lệ, lúc này bạn sẽ nhận được một lỗi như là: Cannot read property "size" of undefined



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

**Đáp án: A**

Trong JavaScript, tất cả các object tương tác bằng tham chiếu (reference) khi thiết lập chúng bằng nhau.

Đầu tiên, biến c giữ một object. Sau đó, chúng ta gán d với tham chiếu c (đang giữ một object)

Khi chúng ta thay đổi object đồng nghĩa với việc thay đổi tất cả chúng.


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

## Đáp án: C

new Number() là một constructor function được xây dựng sẵn. Mặc dù nó trông giống như một số, nhưng nó không thực sự là một số: Nó có một loạt các tính năng bổ sung và là một đối tượng.

Khi chúng ta sử dụng toán tử ==, nó chỉ kiểm tra xem nó có cùng giá trị hay không. Cả hai đều có giá trị là 3, vì vậy nó trả về true.

Tuy nhiên, khi chúng ta sử dụng toán tử ===, thì sẽ phải so sánh cả giá trị và cả kiểu của nó. Do new Number() không phải là một số, nó là một object.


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

**Đáp án: C**
Javascript là một dynamic language: Chúng ta không chỉ định kiểu biến nhất định là gì.

Giá trị có thể tự động được chuyển thành một loại mà bạn chưa biết, đó là tiềm ẩn được gọi là loại implicit type coercion (ép buộc). Coercion được chuyển đổi từ một kiểu này sang kiểu khác.

Trong ví dụ này, JavaScript đã chuyển đổi số 1 thành một string để hàm có ý nghĩa và trả về một giá trị. Trong quá trình cộng kiểu number (1) và kiểu string ('2'), number đã được coi là một string.

Vì vậy khi sử dụng toán tử + để cộng hai chuỗi lại với nhau như '1' + '2' sẽ trả về kết quả là '12'.


## Câu 8: Sự khác biệt của number++ và ++number là gì?

```
let number = 0;
console.log(number++);
console.log(++number);
console.log(number);
```

Đáp án: C


Toán tử ++ được thêm làm hậu tố hoạt động như sau:

Đầu tiên nó trả về giá trị
Sau đó mới tăng lên một đơn vị

Toán tử ++ được thêm làm tiền tố hoạt động như sau:

Đầu tiên nó tăng lên một đơn vị
Sau đó trả về giá trị

Kết quả như sau:
```
let number = 0;
console.log(number++); //Log ra number sau đó mới tăng number lên 1 đơn vị
console.log(++number); //Tăng number lên 1 đơn vị, number = 2 và log ra console
console.log(number); // Log ra giá trị number hiện tại là 2
```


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

Toán tử spread ... (... args) trả về một mảng các đối số. Mảng là một object, vì thế typeof args sẽ trả về object


## Câu hỏi 10: Dữ liệu được lưu trữ trong sessionStorage bị xóa khi nào?
```
sessionStorage.setItem("cool_secret", 123);
```

A: Mãi Mãi, các dữ liệu không bị mất. \
B: Khi người dùng đóng tab. \
C: Khi người đóng lại toàn bộ trình duyệt, không chỉ là đóng tab. \
D: Khi người dùng dùng tắt máy tính của họ.

**Đáp án: B**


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



Chúng ta có một hàm setTimeout và gọi nó trước. Tuy nhiên, nó đã được log cuối cùng.

Điều này là do trong các trình duyệt, chúng ta không chỉ có runtime engine, chúng ta cũng có một thứ gọi là WebAPI. WebAPI cung cấp cho chúng ta hàm setTimeout để bắt đầu, và ví dụ như DOM.

Sau khi callback được đẩy lên WebAPI, chính hàm setTimeout (nhưng không phải là callback!) Được bật ra khỏi stack.

Bây giờ, foo được gọi và 'First' đang được log.

foo được bật ra khỏi stack, và baz được gọi. 'Third' được log

WebAPI không thể chờ đẩy nhiệm vụ vào vào stack bất cứ khi nào nó sẵn sàng. Thay vào đó, nó đẩy hàm callback đến một thứ gọi là hàng đợi (queue).

Đây là nơi một vòng lặp sự kiện bắt đầu hoạt động. Một vòng lặp sự kiện nhìn vào stack và nhiệm vụ trong hàng đợi. Nếu stack trống, nó sẽ lấy nhiệm vụ đầu tiên trên hàng đợi và đẩy nó lên stack.

Lúc này bar được gọi, 'Second' được log và nó bật ra khỏi stack.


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


Nếu chúng ta click vào p, chúng ta sẽ thấy hai bản ghi: p và div.

Trong quá trình truyền bá sự kiện, có 3 giai đoạn: bắt giữ (capturing), nhắm mục tiêu (target) và sủi bọt (bubbling).

Theo mặc định, các trình xử lý sự kiện (event handlers) được thực thi trong giai đoạn sủi bọt (trừ khi bạn đặt useCapture thành true). Nó đi từ phần tử lồng sâu nhất ra bên ngoài.

Phương thức stopPropagation() của đối tượng event được sử dụng để ngăn không cho sự kiện lan toả lên các phần tử mẹ của phần tử mà ở đó diễn ra sự kiện.

## Câu hỏi 13: Slice  vs Splice?

```
let a = [1,2,3,4,5,6,7,8]; 
console.log(a.slice(1,3));


let b = [1,2,3,4,5,6,7,8]; 
console.log(b.splice(1,3), b);

```
```
 [2, 3]
 [2, 3, 4] [1, 5, 6, 7, 8]
```


**Slice: **
  + Không sửa đổi mảng ban đầu
  + Khi không có arg: Slice, nó sẽ trả về một shallow copy
  + Với slice, đối số thứ 2 là 1 index

**Splice **
   + Trả về một mảng chứa các phần tử đã xóa. Nếu bạn không lưu giá trị này, bạn sẽ mất các phần tử đã xóa và không thể sử dụng chúng sau này.
   + Với splice đối số thứ 2 là 1 số đếm, số phần tử bạn muốn cắt.


