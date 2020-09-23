- Trong React có nhiều cách để hiển thị HTML trong một trang web. 
- React renders HTML tới web page bằng cách sử dụng một function được gọi là **ReactDOM.render()**
### Hàm Render
- Hàm **ReactDOM.render()** nhận 2 tham số truyền vào là HTML code và HTML element.
- Mục đích của function là để hiển thị HTML code cụ thể bên trong HTML element cụ thể.

Ví dụ:

```
ReactDOM.render(<p>Hello<p>, document.getElementById('root'))
```

Kết quả được hiển thị trong <div id="root"> element:
```
<body>

  <div id="root"></div>

</body>
```
### HTML code
- HTML code dưới đây sử dụng JSX, nó cho phép viết HTML tags bên trong code JavaScript:

Ví dụ:
- Tạo một biến để chứa code HTML và hiển thị nó trong node root:
```
const myelement = (
  <table>
    <tr>
      <th>Name</th>
    </tr>
    <tr>
      <td>John</td>
    </tr>
    <tr>
      <td>Elsa</td>
    </tr>
  </table>
);

ReactDOM.render(myelement, document.getElementById('root'));
```
### Node Root
- Node root là HTML element, nơi mà ta muốn hiển thị kết quả.
- Nó giống như một **container** để chứa nội dung được quản lý bởi React
- Nó không phải là một <div> element và không phải là thành phần có id='root':

Ví dụ:
- node root có thể được gọi bằng bất cứ tên gì:
```
<body>

  <header id="sandy"></header>

</body>
```
- Hiển thị kết quả trong <header id="sandy"> element:
```
ReactDOM.render(<p>Hallo</p>, document.getElementById('sandy'));

```