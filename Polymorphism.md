
Polymorphism means existing in many forms. Variables, functions, and objects can exist in multiple forms. There are two types of polymorphism which are run time polymorphism and compile-time polymorphism. Run time can take a different form while the application is running and compile-time can take a different form during compilation.
 


### Example :
A real-life example of polymorphism, a person at the same time can have different characteristics. Like a man at the same time is a father, a husband, an employee. So the same person possesses different behavior in different situations. This is called polymorphism.

![image](https://user-images.githubusercontent.com/89478222/144726598-63a46176-e9bd-4534-9d1a-1b20fd2739d9.png)

### Example Code
```
using namespace std;
class Polymorphism
{
	public:
	// function with 1 int parameter
	void display(int x)
	{
		cout << "Age of person is " << x << endl;
	}

	// function with same name but 1 double parameter
	void display(double x)
	{
		cout << "Age of person is " << x << endl;
	}
// function with same name and 2 int parameters
void display(int x, int y)
	{
		cout << "Age and weight of person is " << x << ",and " << y << endl;
	}
};

int main() {

	Polymorphism person;

	// Which function is called will depend on the parameters passed
	person.display(32);
	person.display(12.5);
	person.display(45,30);
	return 0;
}
```
