A constructor is a special method of a class or structure in object-oriented programming.It enables an object to initialize itself at the time of its creation without the need to make a separate call to the instance method. It looks like a method but it is different from the method in two ways as follow :
1)	A constructor always has the same name as the class whose instance   members they initialize.        
2)	It also does not have a return type and not even void like methods. It causes  the compiler to automatically call the constructor whenever an object of the class is created.

Constructor is generally used to define the class variables.


![image](https://user-images.githubusercontent.com/89478222/144726312-5f10acc8-2f4a-4908-a8d3-60fbaba8fefe.png)

```
#include <iostream>
using namespace std;
class Employee {
   public:
       int id;//data member (also instance variable)
       string name;//data member(also instance variable)
       float salary;

       // constructor
       Employee(int tId, string tName, float tSalery)
        {
            id = tId;
            name = tName;
            salary = tSalery;
        }
       void display()
        {
            cout<<"\nID :"<<id
                <<"\nName :"<<name
                <<"\nSalery :"<<salary<<endl;
        }
};
int main(void) {
    Employee emp1 =Employee(1100, "Serjio", 500000); //creating an object of Employee
    Employee emp2=Employee(1101, "Berlin", 300000);
    emp1.display();
    emp2.display();
    return 0;
```
