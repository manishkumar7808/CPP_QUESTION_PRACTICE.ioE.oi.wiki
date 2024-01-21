
#include<iostream>
#include<math.h>
using namespace std;

int main()
{
	int n;
	cout<<"Enter a number"<<endl;
	cin>>n;
	int s=sqrt(n);// perfect square kabhi bhi decimal me nhi hota hai 
	// suppose 16=4 ye hoga but 17=4.123.
	if(s*s==n){
		cout<<"Number is a perfect square"<< endl;
		
	}
	else{
			cout<<"Number is not  a perfect square"<< endl;
	}
	
}
//output
Enter a number
16
Number is a perfect square

Enter a number
17
Number is not  a perfect square