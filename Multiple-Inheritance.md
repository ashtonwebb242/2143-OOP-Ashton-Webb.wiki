Multiple Inheritance is a type of inheritance where you can derive a class from multiple classes. This means that a derived class inherits properties or behaviour from multiple base classes.
Multiple inheritance is the process that enables a derived class to acquire member functions, properties, characteristics from more than one base class.

### Example 
Let there are three classes: Child, Mother and Father.Here child inherits its properties from mother as well as father.So this is a type of Multiple Inheritance.

![image](https://user-images.githubusercontent.com/89478222/144726522-46b0546e-905f-4f85-8ab4-ea0bae2c9981.png)
```
#include <iostream>
using namespace std;

class Mother {
  public:
      bool isSoft,isSmiley;
};

class Father {
  public:
    bool isDaring,isAngry;
};

class Child: public Mother, public Father 
{
    public:
        bool isIntelligent;
        
    
};

int main() {
    Child c1,c2;
        // child inheriting properties from Father and mother
    c1.isAngry =true;
    c1.isIntelligent =true;
    c1.isSmiley =false;
    
    c2.isDaring =true;
    c2.isSmiley=true;
    c2.isIntelligent =false;
    
    return 0;
}
```