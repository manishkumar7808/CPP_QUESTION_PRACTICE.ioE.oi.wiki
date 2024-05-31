************************* degree celsius into Fahrenheit********************
	#include<iostream>
	using namespace std;
	
	int main()
	{
		// TAKE TWO VARIABLE 
		float C, F;
		cout<<"Enter temperature in degree celsius"<<endl;
		cin>>C;
		F=(C*9/5)+32; // formula
		cout<<"Temperature in Fahrenheit"<<F;
	}

//output
Enter temperature in degree celsius
37
Temperature in Fahrenheit 98.6
// or
Enter temperature in degree celsius
38
Temperature in Fahrenheit 100.4

// Note:-
formula to convert degree celsius into Fahrenheit
-> F=9/5*(C+32)
formula to convert  Fahrenheit into degree celsius
-> C=5/9*(F-32)