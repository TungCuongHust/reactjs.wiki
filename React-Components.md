- Các components giống như các function để trả về HTML elements.
- Các components là các thành phần độc lập và có tính tái sử dụng. Chúng phục vụ mục đích tương tự như các Javascript function, nhưng hoạt động độc lập và trả về HTML thông hàm render.
- Các components có 2 loại:
  - Class components
  - Function components
- Dưới đây sẽ tập trung vào Class components.
### Tạo một Class Component
- Khi tạo một React Component, tên của component phải bắt đầu bằng một chữ cái viết hoa.
- Component phải bao gồm khai báo **extends React.Component**, khai báo này tạo ra một kế thừa từ React.Component, và cho ta một component truy cập tới các functions của React.Component.
- Component cũng yêu cầu một method **render()**, method này sẽ trả về HTML.
Ví dụ:
- Tạo một Class component là **Car**
```
class Car extends React.Component {
  render() {
    return <h2>Hi, I am a Car!</h2>;
  }
}
```
- Bây giờ React application có một component được gọi là Car, nó trả về một <h2> element.
- Để sử dụng  component này trong application, sử dụng cú pháp tương tự như HTML thông thường: <Car/>
Ví dụ:
- Hiển thị Car component trong "root" element:
```
ReactDOM.render(<Car />, document.getElementById('root'));
```
### Tạo một Function Component.
- Ở đây giống ví dụ ở trên nhưng được tạo bằng một Function component.
- Một Function component cũng trả về HTML, và hoạt động khá giống với Class component, nhưng Class components có một số mở rộng và sẽ được đề cập dưới đây.
Ví dụ:
- Tạo một Function component được gọi là **Car**
```
function Car() {
  return <h2>Hi, I am also a Car!</h2>;
}
```
- Một lần nữa React Application có một Car component.
- Tham chiếu tới Car component như HTML thông thường (ngoại trừ trong React, các components phải bắt đầu bằng chữ viết hoa):
Ví dụ:
- Hiển thị **Car** component trong "root" element:
```
ReactDOM.render(<Car />, document.getElementById('root'));
```
### Component Constructor
- Nếu có một constructor() function trong component, hàm này sẽ được gọi khi component được khởi tạo.
- constructor function là nơi khởi tạo các thuộc tính của các component.
- Trong React, các thuộc tính nên được giữ trong một object được gọi là state.
- Constructor function cũng là nơi để gọi tới component cha bằng khai báo super(), nó thực thi constructor function của component cha và component  kế thừa component cha đó sẽ có quyền truy cập tới tất cả các function của component cha (React.Component)
Ví dụ:
- Tạo một constructor function trong Car component, và thêm một thuộc tính color:
```
class Car extends React.Component{
    constructor(){
       super();
       this.state = {color: "red"};
    }
    render(){
        return <h2> I am a Car!</h2>
    }
}
```
- Sử dụng thuộc tính color trong render() function:
Ví dụ:
```
class Car extends React.Component{
   constructor(){
       super();
       this.state = {color: "red"};
   }
   render(){
       return <h2> I am a {this.state.color} Car!<h2>;
   }
}
```
