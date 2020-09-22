- ES6 viết tắt (stands) của ECMAScript 6
- React sử dụng ES6, cần phải biết một số tính năng như:
  - Classes
  - Arrow Functions
  - Variables (let, const, var)
### Classes
ES6 giới thiệu classes.
- Một class là một loại của function, nhưng thay vì sử dụng keyword **function** để khởi tạo nó thì chúng ta sử dụng keyword **class**, và các thuộc tính được gán bên trong phương thức **contructor()**

#### Class Inheritance (tính kế thừa)
- Để taọ một lớp kế thừa, sử dụng từ khóa **extends**
- Một class kế thừa một class thì sẽ kế thừa tất cả các methods của class đó.
- Ví dụ:
```
class Car {
  constructor(name) {
    this.brand = name;
  }

  present() {
    return 'I have a ' + this.brand;
  }
}

class Model extends Car {
  constructor(name, mod) {
    super(name);
    this.model = mod;
  }  
  show() {
      return this.present() + ', it is a ' + this.model
  }
}
mycar = new Model("Ford", "Mustang");
mycar.show();
```
Phương thức super() sẽ tham chiếu đến class cha. Việc gọi method super() trong method contructor của class con ở trên là gọi đến method contructor của class cha và lấy quyền truy cập tới các thuộc tính và các phương thức của class cha. 


