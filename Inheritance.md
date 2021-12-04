Inheritance is one of the core concepts of object-oriented programming (OOP) languages. It is a mechanism where you can derive a class from another class that shares a set of attributes and methods.

### Example
Let you have a car class with properties like color , number of weeks , maximum speed.Now we want another class SportsCar which shares some attributes common with car class, here we use inheritance to extend the SportsCar from Car class.

![image](https://user-images.githubusercontent.com/89478222/144726497-821001c1-0306-405e-b408-778c7f06319e.png)
```
// C++ program for inheritance
#include <iostream>
using namespace std;

// base class
class Car {
public:
    int CarUin,NoOfWeels;
    string color;
    double maxSpeed;

};

// sub class derived from a single base classe
class SportsCar: public Car{
    public:
    bool isAutomatic;

};

// main function
int main()
{
	Car simpleCar;
	simpleCar.CarUin =100234;
	simpleCar.NoOfWeels =4;
	simpleCar.color="Blue";
	simpleCar.maxSpeed =120;

	SportsCar myNewCar;

	myNewCar.CarUin =102354;
	myNewCar.NoOfWeels =4;
	myNewCar.color="Black";
	myNewCar.maxSpeed =320;
	myNewCar.isAutomatic =1;  //extra feature

	return 0;
}
```

