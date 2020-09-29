- Props là các đối số truyền vào các React components.
- Props được truyền tới các component thông qua HTML attributes.
### React Props
- React Props thì giống như các đối số của function trong Javascript và các attributes trong HTML.
- Để gửi props vào trong một component, sử dụng cú pháp giống như các HTML attributes:
Ví dụ:
- Thêm một thuộc tính "brand" tới thành phần Car:
```
const myelement = <Car brand="Ford" />;
```
- Component nhận được đối số dưới dạng một **props** object:
Ví dụ:
- Sử dụng branch attribute trong component:
```
class Car extends React.Component{
     render(){
         retturn <h2> I am a {this.props.brand}!</h2>;
     }
}
```
### Truyền dữ liệu
- props cũng là cách truyền dữ liệu từ một component tới component khác, dưới dạng các tham số.
Ví dụ:
- Gửi thuộc tính "brand" từ Garage component tới Car component:
```
class Car extends React.Component{
    render(){
         return <h2> I am a {this.props.brand}!</h2>
    }
}
class Garage extends React.Component{
    render(){
       return(
         <div>
         <h1>Who lives in my garage?</h1>
         <Car brand="Ford"/>
         </div>
       );
    }
}
ReactDOM.render(<Garage/>, document.getElementById('root'));
```
- Nếu có một biến để gửi chứ không phải một string như ở trên, ta chỉ cần đặt tên bên trong dấu ngoặc nhọn:
Ví dụ:
- Tạo một biến được được đặt tên là "carname" và gửi nó tới Car component:
```
class Car extends React.Component{
     render(){
           return <h2>I am a {this.props.brand}!</h2>;
     }
}

class Garage extends React.Component{
     render(){
         const carname = "Ford";
         return(
              <div>
              <h1>Who lives in my garage?</h1>
              <Car brand={carname} />
         );
     }
}
ReactDOM.render(<Garage/>, document.getElementById('root'));
```
- Hoặc nếu nó có một object:
Ví dụ:
- Tạo một object được đặt tên là "carinfo" và gửi nó tới Car component:
```
Class Car extends React.Component{
    render(){
        return <h2>I am a {this.props.brand.model}!</h2>;
    }
}

class Garage extends React.Component{
   render(){
       const carinfo = {name: "Ford", model: "Mustang"};
       return(
           <div>
           <h1>Who lives in my garage?</h1>
           <Car brand={carinfo} />
           </div>
       )
   }
}
ReactDOM.render(<Garage/>, document.getElementById('root'));
```
### Props trong Constructor
- Nếu component có một hàm constructor, props luôn được chuyển vào constructor và cả React.Component thông qua super() method.
Ví dụ:
```
class Car extends React.Component {
  constructor(props) {
    super(props);
  }
  render() {
    return <h2>I am a {this.props.model}!</h2>;
  }
}

ReactDOM.render(<Car model="Mustang"/>, document.getElementById('root'));
```
- **Lưu ý**: React props chỉ cho phép đọc! và sẽ phát sinh lỗi nếu ta cố gắng thay đổi giá trị của chúng.