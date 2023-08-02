
#include <iostream>
using namespace std;

       int main(){
       	int year;
       	cout<<"enter a year"<<endl;
       	cin>>year;
       	if(year%400==0 && year%100==0 && year%4==0)
	   {
	   
	       cout<<"Leap year"<<endl;
	   }
	   else if (year%400!=0 && year%100==0 &&year%4==0)
   {
   	cout<<"not a leap year"<<endl;
   }
   else if(year%400!=0 && year%100!=0 &&year%4==0)
   {
   	   	cout<<"leap year"<<endl;
   }
   else
   {
   	cout<<"not a leap year"<<endl;
   }
}

//output
enter a year
1600
Leap year

enter a year
1700
not a leap year 

enter a year
2004
leap year

enter a year
2003
not a leap year 