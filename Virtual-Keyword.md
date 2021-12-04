
The "Virtual" keyword means that the method and variable are marked as virtual in base class. You can override the derived class and change the definition of that method, it's useful when you perform the Late Binding (Dynamic Binding).
```
#include <iostream>
using namespace std;
class First
{
    public:
    void virtual display1()
    {
        cout << " Message from the class A\n ";
    }
    void display2()
    {
        cout << " Message from the class A\n ";
    }
};
class Second :public First
{
    public:
    void display1()
    {
        cout << "Message from the class B\n";
    }
    void display2()
    {
        cout << "Message from the class B\n";
    }
};
int main()
{
    First* obj1;       // super class pointer
    Second obj2;     // child class object
    obj1 = &obj2;
    obj1->display1();     // Late Binding Occurs
    obj1->display2();     
}
```