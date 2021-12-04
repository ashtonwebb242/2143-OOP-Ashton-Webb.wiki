In object-oriented programming, a friend function, that is a "friend" of a given class, is a function that is given the same access as methods to private and protected data. [1]
A friend function is declared by the class that is granting access, so friend functions are part of the class interface, like methods.It is sometimes useful to allow a particular class to access private members of other class.
For example, a LinkedList class may be allowed to access private members of Node. 

### Example Code
```
#include <iostream>
using namespace std;

class First; // Forward declaration of class First in order for example to compile.
class Second {
  private:
      int Var1 = 0;
  public:
      void show(Second& x, First& y);
      friend void show(Second& x, First& y); // declaration of global friend
};

class First {
  private:
      int Var2 = 6;
  public:
      friend void show(Second& x, First& y); // declaration of global friend
      friend void Second::show(Second& x, First& y); // declaration of friend from other class
};

// Definition of a member function of Second; this member is a friend of First
void Second::show(Second& x, First& y) {
  cout << "Show via function member of Bar" << endl;
  cout << "Bar::a = " << x.Var1 << endl;
  cout << "Foo::b = " << y.Var2 << endl;
}

// Friend for Second and First, definition of global function
void show(Second& x, First& y) {
  cout << "Show via global function" << endl;
  cout << "Bar::a = " << x.Var1 << endl;
  cout << "Foo::b = " << y.Var2 << endl;
}

int main() {
   First obj1;
   Second obj2;

   show(obj2,obj1);
   show(obj2,obj1);
}
```