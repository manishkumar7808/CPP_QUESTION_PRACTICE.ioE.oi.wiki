//                                                   ************************PATTERN H- LETTER************************


#include<iostream>
using namespace std;

int main()
{
	int i,j;
	for(i=1;i<=9;i++)    // row ke liye loop chlaye hai 
	{
		for(j=1;j<=9;j++)    //column ke liye loop chlaye
		{
			if(j==1 || j==9 || i==5)    // condition ko check kiye hai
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

// output

*       *
*       *
*       *
*       *
*********
*       *
*       *
*       *
*       *