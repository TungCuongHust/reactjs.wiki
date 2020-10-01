- React component có một **state** object
- **State** object là nơi ta lưu trữ các giá trị thuộc tính của component.
- Khi **state** object thay đổi, component sẽ render lại.
### Tạo **State** Object
- **State** object được khởi tạo trong constructor:

Ví dụ:
- Chỉ định **state** object trong constructor method:
```
class Car extends React.Component{
    constructor(props){
       super(props);
       this.state = {brand: "Ford"};
    }
    return(
       <div>
           <h1> My Car</h1>
       </div>
    );
    }
}
```
- **State** object có thể chứa bao nhiêu thuộc tích tùy thích

Ví dụ:
- Xác định tất cả các thuộc tất cả các thuộc tính mà component cần:
```
class Car extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      brand: "Ford",
      model: "Mustang",
      color: "red",
      year: 1964
    };
  }
  render() {
    return (
      <div>
        <h1>My Car</h1>
      </div>
    );
  }
}
```
### Sử dụng **state** Object
- Tham chiếu tới **state** object ở bất kỳ đâu trong component bằng cách sử dụng cú pháp **this.state.propertyname**

Ví dụ:
- Tham chiếu tới **state** object trong **render()** method:
```
class Car extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      brand: "Ford",
      model: "Mustang",
      color: "red",
      year: 1964
    };
  }
  changeColor = () => {
    this.setState({color: "blue"});
  }
  render() {
    return (
      <div>
        <h1>My {this.state.brand}</h1>
        <p>
          It is a {this.state.color}
          {this.state.model}
          from {this.state.year}.
        </p>
        <button
          type="button"
          onClick={this.changeColor}
        >Change color</button>
      </div>
    );
  }
}
```
- **Lưu ý**: Luôn sử dụng **setState()** method để thay đổi state object, nó sẽ đảm bảo component biết state đã được thay đổi và gọi render() method (và tất cả các lifecycle method khác)