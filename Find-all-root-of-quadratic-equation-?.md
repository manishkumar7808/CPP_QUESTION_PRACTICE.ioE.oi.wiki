#include<iostream>
#include<cmath>
using namespace std;

int main(){
	// variable d=determinant & r= root
	int a,b,c,d,r1,r2;
	cout<<"Enter value of a b and c"<<endl;
	cin>>a>>b>>c;
	d=b*b-4*a*c;
	if(d>0){
		cout<<"Roots are real and unequal"<<endl;
		r1=(-b+sqrt(d))/(2*a);
		r2=(-b-sqrt(d))/(2*a);
		cout<<r1<<" "<<r2;
	}
	else if(d==0){
		cout<<"Roots are real and equal"<<endl;
		r1=-b/ (2*a);
	    r2=-b/ (2*a);
	    cout<<r1<<" "<<r2;
	}
	else{
		cout<<"Roots are imaginary"<<endl;
	}
}

//output
Enter value of a b and c
1
-5
6
Roots are real and unequal
3 2

Enter value of a b and c
1
-6
9
Roots are real and equal
3 3

Enter value of a b and c
4
2
6
Roots are imaginary

