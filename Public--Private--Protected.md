Public , Private and Protected are referred to as three access modifiers in Object Oriented Programming.Access Modifiers or Access Specifiers in a class are used to assign the accessibility to the class members.That is, it sets some restrictions on the class members not to get directly accessed by the outside functions. 
Meaning of all three are as follow :
private - Only the current class will have access to the field or method.
protected - Only the current class and subclasses (and sometimes also same-package classes) of this class will have access to the field or method.
public - Any class can refer to the field or call the method.


![image](https://user-images.githubusercontent.com/89478222/144726234-6434fc25-dec1-4716-b264-49eba789d5ba.png)

![image](https://user-images.githubusercontent.com/89478222/144726241-9b7992d5-d580-4e5f-bd3e-2be3374560d7.png)

### Example Code : 
```
#include<iostream>
using namespace std;


class Base {
    public:
        int x;
    protected:
        int y;
    private:
        int z;

    public:
    void setVlue()
    {
         x =10;y=15;z=20;
    }
    void display()
    {
      cout<<x<<"\t"<<y<<"\t"<<z<<endl;
    }
};

class PublicDerived: public Base {
    public:
    void display()
    {
      cout<<x<<"\t"<<y<<"\t"<<endl;
    }
    // x is public
    // y is protected
    // z is not accessible from PublicDerived
};

class ProtectedDerived: protected Base {

    public:
    void display()
    {
      cout<<x<<"\t"<<y<<"\t"<<endl;
    }
    // x is protected
    // y is protected
    // z is not accessible from ProtectedDerived
};

class PrivateDerived: private Base {
    public:
    void display()
    {
      cout<<x<<"\t"<<y<<"\t"<<endl;
    }
    // x is private
    // y is private
    // z is not accessible from PrivateDerived
};

int main()
{
    Base b1;
    PublicDerived p;
    PrivateDerived q;
    ProtectedDerived r;

    b1.setVlue();
    b1.display();

    p.display();
    p.setVlue();

//    q.setVlue();
    q.display();

//    r.setVlue();
    r.display();

}

```