In Object Oriented Programming(OOP’s) the term abstraction means showing only essential attributes and hiding unnecessary information.
In a class we make some parameters and methods private which means these parameters and functions are abstracted from the outer world.
Example :-
A normal software user is only concerned with the GUI & functionality it provides and not in the code by which it is working.So, the code information is abstracted from the user.

![image](https://user-images.githubusercontent.com/89478222/144726702-d6c46783-83a5-4bbf-b858-ba7450cbbed8.png)

### Example Code
```
/* In this code rectangle parameters are abstracted from the outer world */
#include<iostream>

using namespace std;
class Rectangle
{
	private:
		float length;
		float width;
	public:
		void setlength(float len)
		{
            length = len;
        }
		void setwidth(float wid)
		{
            width = wid;
		}
		float perimeter()
		{
		    return (2 * length + 2 * width);
		}
		float area()
		{
		    return length * width;
		}
		void show()
		{
		    cout << "Length: " << length << " Width: " << width;
		}
};


int main()
{
    Rectangle first;
	first.setlength(5);
	first.setwidth(2.5);
	cout << "First rectangle: ";
	first.show();
	cout << endl << "Area: " << first.area() << "Perimeter: " << first.perimeter() << endl << endl;
}
```