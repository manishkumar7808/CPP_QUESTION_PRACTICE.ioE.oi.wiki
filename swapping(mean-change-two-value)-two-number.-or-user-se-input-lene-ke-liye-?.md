//output ke liye 

#include<iostream>

using namespace std;
int main()
{
	int a=10,b=20,c;
	c=a;
	a=b;
	b=c;
	cout<<"swapping value is :"<<a<<" "<<b;
}

//output
swapping value is :20 10

//user se input lene ke liye

#include<iostream>

using namespace std;
int main()
{
int a,b,c;
cout<<"enter two numbers"<<endl;
cin>>a>>b;
c=a;
a=b;
b=c;
cout<<"swapping value is :"<<a<<" "<<b;	
}

//output
enter two numbers
15
46
