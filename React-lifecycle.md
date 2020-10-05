### Vòng đời của các Components
- Mỗi component trong React có một vòng đời mà ta có thể theo dõi và thao tác trong 3 phases chính của nó.
- 3 phases là:
  - **Mounting**
  - **Updating**
  - **Unmounting**
## Mounting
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
}
ReactDOM.render(<Header favcol="yellow"/>, document.getElementById('root'));
```
### render
- **render()** method là bắt buộc, và là method xuất HTML ra DOM.

Ví dụ:
- Một component đơn giản với một phương thức render() đơn giản:
```
class Header extends React.Component{
    render(){
        return(
           <h1> This is the content of the Header component</h1>
        );
    }
}
ReactDOM.render(<Header/>, document.getElementById('root'));
```
### componentDidMount
- **componentDidMount()** method được gọi sau khi component được render.
- Phương thức này là nơi đặt các câu lệnh để thay đổi component ở tronng DOM.

Ví dụ:
- Đầu tiên favoritecolor là red, nhưng sau đó 1 giây, thì nó là yellow:
```
class Header extends React.Component{
    constructor(props){
       super(props);
       this.state = {favoritecolor: "red"};
    }
    componentDidMount(){
         setTimeout(() => {
              this.setState({favoritecolor: "yellow"})
         } 
    }
    render(){
       return(
           <h1>My favorite color is {this.state.favoritecolor}</h1>
       );
    }
}
ReactDOM.render(<Header/>, document.getElementById('root'));
```
### Updating
- Phase tiếp theo trong lifecycle là khi một component được update.
- Một component được cập nhật bất cứ khi nào có sự thay đổi trong **state** và **props** của component
- React có 5 phương thức tích hợp, và được gọi theo thứ tự này khi một component được update.
 1. getDerivedStateFromProps()
 2. shouldComponentUpdate()
 3. render()
 4. getSnapshotBeforeUpdate()
 5. componentDidUpdate()
- render() method là bắt buộc và luôn luôn được gọi, những phương thức khác là tùy chọn và sẽ được gọi nếu ta định nghĩa chúng.
### getDerivedStateFromProps
- Khi update, phương thức **getDerivedStateFromProps** được gọi. Đây là method đầu tiên được gọi khi một component được update.
- Phương thức này dùng để thiết lập **state **object dựa trên việc khởi tạo props.
- Ví dụ dưới đây có một nút thay đổi favorite color thành blue, nhưng vì phương thức getDerivedStateFromProps() đã được gọi, và nó cập nhật  state với color từ favcol attribute, favorite color vẫn được render là yellow:

Ví dụ:
- Nếu component được update, phương thức **getDerivedStateFromProps()** được gọi:
```
class Header extends React.Component {
  constructor(props) {
    super(props);
    this.state = {favoritecolor: "red"};
  }
  static getDerivedStateFromProps(props, state) {
    return {favoritecolor: props.favcol };
  }
  changeColor = () => {
    this.setState({favoritecolor: "blue"});
  }
  render() {
    return (
      <div>
      <h1>My Favorite Color is {this.state.favoritecolor}</h1>
      <button type="button" onClick={this.changeColor}>Change color</button>
      </div>
    );
  }
}

ReactDOM.render(<Header favcol="yellow"/>, document.getElementById('root'));
```
### shouldComponentUpdate
- Trong phương thức **shouldComponentUpdate()**, ta có thể trả về một giá trị Boolean cụ thể để xác định rằng liệu React có nên tiếp tục render hay không.
- Mặc định giá trị là **true**
- Ví dụ dưới đây cho thấy điều gì xảy ra khi **shouldComponentUpdate()** method trả về **false**:

Ví dụ:
- Dừng component rendering ở bất kỳ cập nhật nào:
```
class Header extends React.Component {
  constructor(props) {
    super(props);
    this.state = {favoritecolor: "red"};
  }
  shouldComponentUpdate() {
    return false;
  }
  changeColor = () => {
    this.setState({favoritecolor: "blue"});
  }
  render() {
    return (
      <div>
      <h1>My Favorite Color is {this.state.favoritecolor}</h1>
      <button type="button" onClick={this.changeColor}>Change color</button>
      </div>
    );
  }
}

ReactDOM.render(<Header />, document.getElementById('root'));
```

Ví dụ:
- Tương tự như ví dụ ở trên, nhưng lần này phương thức **shouldComponentUpdate()** trả về **true**:
```
class Header extends React.Component {
  constructor(props) {
    super(props);
    this.state = {favoritecolor: "red"};
  }
  shouldComponentUpdate() {
    return true;
  }
  changeColor = () => {
    this.setState({favoritecolor: "blue"});
  }
  render() {
    return (
      <div>
      <h1>My Favorite Color is {this.state.favoritecolor}</h1>
      <button type="button" onClick={this.changeColor}>Change color</button>
      </div>
    );
  }
}

ReactDOM.render(<Header />, document.getElementById('root'));
```
### render
- Phương thức **render()** được gọi khi một component được update, nó phải được render lại HTML thành DOM khi có thay đổi mới.
- Ví dụ dưới đây có một nút để thay đổi favorite color thành blue:

Ví dụ:
- click vào nút để tạo ra thay đổi trong state của component:
```
class Header extends React.Component{
   constructor(props){
      super(props);
      this.state = {favoritecolor: "red"};
   }
    changeColor = () => {
        this.setState({favoritecolor: "blue"});
    }
    render() {
        return(
           <div>
           <h1>My Favorite Color is {this.state.favoritecolor}</h1>
           <button type="button" onClick={this.changeColor}>Change color</button>
           </div>
        );
    }
}
ReactDOM.render(<Header/>, document.getElementById('root'));
```
### getSnapshotBeforeUpdate
- Trong getSnapshotBeforeUpdate() method, ta có thể truy cập tới props và state trước khi update, nghĩa là ngay cả sau khi update, ta có thể kiểm tra các giá trị trước khi update.
- Nếu có getSnapshotBeforeUpdate() method , ta cũng nên bao gồm cả phương thức componentDidUpdate(), nếu không thì sẽ gặp lỗi.
