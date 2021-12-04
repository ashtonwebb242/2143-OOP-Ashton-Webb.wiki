A method in object-oriented programming is a procedure associated with a class. A method defines the behavior of the objects that are created from the class. Another way to say this is that a method is an action that an object is able to perform.
It operates on any object of the class of which it is a member, and has access to all the members of a class for that object.

Example :-
Let we have a person class.Then methods are the activities which a person object performs with parameters of class.Like walking() or eating() can be methods of Person class.

![image](https://user-images.githubusercontent.com/89478222/144702160-3f28a95e-e273-4c34-8b85-c530c963612b.png)

## Example Code
```
#include <iostream>
using namespace std;
class Person {
   public:
      int id;//data member (also instance variable)
      string name;//data member(also instance variable)

      void playing()
      {
          cout<<name<<" Is playing\n";
      }

      void dancing()
      {
          cout<<name<<" is dancing\n";
      }
};
int main() {
    Person p1,p2; //creating an object of Person
    p1.id = 201;
    p1.name = "Jhon";
    cout<<p1.id<<endl;
    cout<<p1.name<<endl;
    p1.dancing();

    p2.id =300;
    p2.name ="Mesi";
    cout<<p2.id<<endl;
    cout<<p2.name<<endl;
    p2.dancing();
    return 0;
}
```