In OOP’s a class is a template that defines the variables and the methods common to all objects of a certain kind.
A class is a way of organizing information about a type of data so a programmer can reuse elements when making multiple instances of that data type
Example:
if a programmer wanted to make three instances of Car, maybe a BMW, a Ferrari, and a Ford instance. The Car class would allow the programmer to store similar information that is unique to each car (they are different models, and maybe different colors, etc.) and associate the appropriate information with each car.
![class pic](https://user-images.githubusercontent.com/89478222/144701613-6dc15456-9c7d-4a84-aaa2-f255198cf59c.png)
### Example Code for a Class:


```class Car
{
    public:
        string model;
        int passengers;
        string color;
        double speed;

    void accelerate()
    {
        speed = speed + 2;
        cout<<speed<<endl;
    }
};
int main()
{

    Car bmw,ferrari;

    bmw.model =  "BMW";
    bmw.passengers =4;
    bmw.color ="blue";
    bmw.speed =100;
    bmw.accelerate();
    cout<<bmw.color<<endl;
    
    ferrari.model "Ferrari";
    ferrari.passengers =2;
    ferrari.color="red";
    ferrari.speed =120;
    ferrari.accelerate();
    cout<<ferrari.model<<endl;
    

}
```

