### Vòng đời của các Components
- Mỗi component trong React có một vòng đời mà ta có thể theo dõi và thao tác trong 3 phases chính của nó.
- 3 phases là:
  - **Mounting**
  - **Updating**
  - **Unmounting**
### Mounting
- Mounting có nghĩa là đưa các thành phần vào trong DOM.
- React có 4 phương thức tích hợp được gọi theo thứ tự này khi mounting một component:
 1. **constructor()**
 2. **getDerivedStateFromProps()**
 3. **render()**
 4. **componentDidMount()**

Phương thức **render()** là bắt buộc và luôn luôn được gọi, các phương thức khác là tùy chọn và sẽ được gọi nếu như ta định nghĩa chúng.

### constructor
- Phương thức **constructor()** được gọi trước bất kì thứ gì, và được gọi khi component khởi tạo, và phương thức constructor() là nơi để thiết lập giá trị khởi tạo cho state và các giá trị khởi tạo khác.
- Phương thức **constructor()** được gọi với **props** như là đối số đầu vào (arguments), ta phải luôn bắt đầu bằng việc gọi **super(props)** trước tiên. Việc này sẽ khởi tạo constructor method của component cha và cho phép component kết thừa các methods từ component cha(**React.Component**).

Ví dụ:
- **constructor** method được gọi bởi React mỗi khi tạo một component:
```
class Header extends React.Component {
  constructor(props) {
    super(props);
    this.state = {favoritecolor: "red"};
  }
  render() {
    return (
      <h1>My Favorite Color is {this.state.favoritecolor}</h1>
    );
  }
}

ReactDOM.render(<Header />, document.getElementById('root'));
```
### getDerivedStateFromProps
- getDerivedStateFromProps() method được gọi ngay trước khi hiển thị các elements trong DOM.
- Đây là nơi để thiết lập **state** object dựa trên các props khởi tạo.
- Nó nhận **state** như một đối số truyền vào, và trả về một object với sự thay đổi của **state**
- Ví dụ dưới đây bắt đầu với favoritecolor là "red", nhưng **getDerivedStateFromProps()** method cập nhật favoritecolor dựa trên **favcol** attribute:

Ví dụ:
- **getDerivedStateFromProps** method được gọi ngay trước phương thức **render**:
```
class Header extends React.Component{
     constructor(props){
          super(props);
          this.state = {favoriecolor: "red"};
     }
     static getDerivedStateFromProps(props,state){
          return {favoritecolor: props.favcol};
     }
     render(){
          return(
              <h1> My Favorite Color is {this.state.favoritecolor}</h1>
          );

}
```