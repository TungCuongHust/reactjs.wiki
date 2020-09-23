### Định nghĩa JSX
- JSX viết tắt của JavaScript XML
- JSX cho phép ta viết HTML trong React.
- JSX giúp viết HTML trong React dễ dàng hơn.
### Coding JSX
- JSX cho phép ta viết HTML element trong JavaScript và thay thế chúng trong DOM mà không có bất kỳ phương thức **createElement()** hoặc **appendChild()**
- JSX chuyển đổi các thẻ HTML thành các React elements.
- Không bắt buộc phải sử dụng JSX, nhưng JSX giúp viết các ứng dụng React dễ dàng hơn. Dưới đây là chứng minh cho điều đó thông qua 2 ví dụ.

Ví dụ 1:

- JSX:
```
const myelement = <h1>I Love JSX!</h1>;

ReactDOM.render(myelement, document.getElementById('root'));
```

Ví dụ 2:
- Không sử dụng JSX:
```
const myelement = React.createElement('h1', {}, 'I do not use JSX!');

ReactDOM.render(myelement, document.getElementById('root'));
```
- Qua ví dụ trên cho thấy JSX cho phép ta viết HTML trực tiếp bên trong JavaScript code
- JSX là một extension của Javascript dựa trên ES6, và được dịch sang JavaScript thông thường trong quá trình runtime
### Biểu thức trong JSX
- Với JSX, ta có thể viết biểu thức bên trong dấu ngoặc nhọn {}.
- Biểu thức có thể là một biến React, hoặc thuộc tính, hoặc bất kì biểu thức JavaScript hợp lệ nào khác. JSX sẽ thực thi biểu thức và trả về kết quả

Ví dụ:

Thực thi biểu thức 5+5
```
const myelement = <h1>React is {5 + 5} times better with JSX</h1>;
```
