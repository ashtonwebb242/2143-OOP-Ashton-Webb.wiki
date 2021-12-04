In Object Oriented Programming (OOP’s) If we create two or more members having the same name but different in number or type of parameter, it is known as overloading.
We can overload methods as well as operators.
Function(Method) Overloading is defined as the process of having two or more functions with the same name, but different in parameters.
Operator Overloading means defining a different meaning of operators for convenience.
### Example :
Let's define a function named Sum() which calculates the sum of 2 variables.
If we want to calculate the sum for three variables then we can define a function with the same name but with three input parameters.This is called overloading.
![image](https://user-images.githubusercontent.com/89478222/144726568-a045ff55-a88e-4e98-89a4-08a1d91a9149.png)
```
#include <iostream>
using namespace std;
class Addition {
    public:
static int sum(int a,int b){
        return a + b;
    }
static int sum(int a, int b, int c)
    {
        return a + b + c;
    }
};
int main(void) {
    Addition a1;                                                    //     class object declaration.
    cout<<"Two value Sum :"<<a1.sum(30, 50)<<endl;
    cout<<"Three value sum :"<<a1.sum(30,50,55);
   return 0;
}
```