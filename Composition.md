Composition is a concept in object-oriented programming that models the relationship between two classes. Composition involves using other classes to build more complex classes and there is no parent/child relationship exists in this case This allows you to model a has-a association between objects.

The main reason to use composition is that it allows you to reuse code without modeling an is-a association as you do by using inheritance. That allows stronger encapsulation and makes your code easier to maintain.

![image](https://user-images.githubusercontent.com/89478222/144726428-72c5b1a3-60b0-4b09-aafd-af05baf2f2a1.png)
```
#include<iostream>
using namespace std;

class CarEngine {
    public:
    void StartEngine()
    {
        cout<<"The car engine has Started.";
    }
    void stopEngine()
    {
        cout<<"The car engine has Stopped.";
    }
};

class Car {
    private:
        string colour;
        int maxi_Speed;

    public:
        void carDetails()
        {
            cout<<"Car Color= "<<colour<<"\n Maximum Speed= "<< maxi_Speed;
        }
    //Setting colour of the car
    void setColour(string color)
    {
        colour = color;
    }

    //Setting maximum car Speed
    void setMaxSpeed(int maxi_Speed)
    {
        maxi_Speed = maxi_Speed;
    }

};

class Honda : public Car
{
    public:
    void HondaStart()
    {
        CarEngine Honda_Engine; //composition
        Honda_Engine.StartEngine();
    }
};

int main()
{
    Honda HondaJazz;
    HondaJazz.setColour("Black");
    HondaJazz.setMaxSpeed(160);
    HondaJazz.carDetails();
    HondaJazz.HondaStart();

}
```