* React là công cụ để xây dựng UI components
- **React tạo một DOM ảo trong memory**
- Thay vì sử dụng trực tiếp DOM của trình duyệt, thì react tạo một DOM ảo trong memory nơi mà nó thực hiện các thao tác cần thiết trước khi tạo thay đổi trên DOM thật (trình duyệt)
- **React chỉ thay đổi những gì cần thay đổi.**
## Các cách viết trong react:
1. Viết trực tiếp React vào trong html
2. Thiết lập môi trường React.
### Viết trực tiếp React vào html
- Đây là cách nhanh nhất để bắt đầu với React.
- Bắt đầu với 3 scripts, 2 cái script đầu tiên là để viết code React trong Javascripts, và cái script thứ 3 là Babel, nó cho phép ta viết cú pháp JSX và ES6 trong các trình duyệt cũ hơn.

Ví dụ:
```
<!DOCTYPE html>
<html>
  <script src="https://unpkg.com/react@16/umd/react.production.min.js"></script>
  <script src="https://unpkg.com/react-dom@16/umd/react-dom.production.min.js"></script>
  <script src="https://unpkg.com/babel-standalone@6.15.0/babel.min.js"></script>
  <body>
  
    <div id="mydiv"></div>

    <script type="text/babel">
      class Hello extends React.Component {
        render() {
          return <h1>Hello World!</h1>
        }
      }

      ReactDOM.render(<Hello />, document.getElementById('mydiv'))
    </script>
  </body>
</html>
```

### Cách thiết lập môi trường  React
- Tạo React app bằng npm và nodejs
- Trước hết cài đặt create-react-app bằng npm:
```
npm install -g create-react-app
```
- Sau đó tạo React app có tên là myfirstreact, ví dụ:
```
npx create-react-app  myfirstreact
```
- Sau đó cd tới myfirstreact rồi gõ:
```
npm start
```