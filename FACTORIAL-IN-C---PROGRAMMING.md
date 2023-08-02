
#include <iostream>
using namespace std;

       int main(){
       int n,i,f;
	   cout<<"Enter a number"<<endl;
	   cin>>n;
	   f=n;
	   for(i=1;i<n;i++)
	   {
	   	f=f*i;
		   }
		cout<<"Factorial value is :"<<f;   	
}

//output

Enter a number
5
Factorial value is :120

NOTE:-
      Agar mujhe 5 ka factorial value  is form me chahiye to.
      5
      5*1=5
      5*2=10
      10*3=30
      30*4=120
      Factorial value is :120

#include <iostream>
using namespace std;

       int main(){
       int n,i,f;
	   cout<<"Enter a number"<<endl;
	   cin>>n;
	   f=n;
	   for(i=1;i<n;i++)
	   {
	   	  cout<<f<<"*"<<i<<"=";
	   	  f=f*i;
	   	  cout<<f<<endl;
	   }
		cout<<"Factorial value is :"<<f;   	
}

// output

Enter a number
5
5*1=5
5*2=10
10*3=30
30*4=120
Factorial value is :120