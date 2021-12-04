In Object-oriented programming(OOP), classes have attributes. Attributes are data stored inside a class or instance and represent the state or quality of the class or instance. In short, attributes store information about the instance.

## Example 

Let we have a class called Human.Then the properties of humans like number of hands, hair color , male or female are are called attributes of human class.
![image](https://user-images.githubusercontent.com/89478222/144702088-b12b68d0-1a14-430e-ad74-8e061eb835e8.png)

## Example Code:

```
#include<iostream>
using namespace std;

class Person
{
    public:
    string name;
    int age;
    int HairColor;
    int NoOfHands;
};
int main()
{
    Person p1;
    p1.age=21;
    p1.HairColor ="Brown";
    p1.name="Jhon";
    p1.NoOfHands =2;
}
```