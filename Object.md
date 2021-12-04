Object is an instance of a class. An object in OOPS is nothing but a self-contained component which consists of methods and properties to make a particular type of data useful.When you send a message to an object, you are asking the object to invoke or execute one of its methods as defined in the class.

Example: 
Let we have a Person class.Then each person in the domain is a object of the class
![image](https://user-images.githubusercontent.com/89478222/144701766-b6299897-0440-423d-bafe-360519e2dcd6.png)

### Example Code of Objects

```#include <iostream>
using namespace std;
class Person {
   public:
      int id;//data member (also instance variable)
      string name;//data member(also instance variable)
};
int main() {
    Person p1; //creating an object of Person
    p1.id = 201;
    p1.name = "Jhon";
    cout<<p1.id<<endl;
    cout<<p1.name<<endl;
    return 0;
}
```

 
