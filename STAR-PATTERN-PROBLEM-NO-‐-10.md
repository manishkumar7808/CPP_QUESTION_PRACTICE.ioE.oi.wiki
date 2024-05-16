                                                      ******************************** PATTERN OF  -"+"********************************

#include<iostream>
using namespace std;

int main()
{
	int i,j;
	for(i=1;i<=9;i++)// row loop
	{
		for(j=1;j<=9;j++) // column loop
		{
			if(j==5 || i==5)// to cheeck condition 
			{
				cout<<"*";
			}
			else
			{
				cout<<" ";
			}
		}
		cout<<"\n";	
		
   }
}

//output
    *
    *
    *
    *
*********
    *
    *
    *
    *