***********************STAR PATTERN PROBLEM NO ‐ 15***********************
#include<iostream>
using namespace std;

int main()
{
       int i,j;
	for(i=1;i<=4;i++)
	{
		for(j=1;j<=5;j++)
		{
			if(j>=i || j<=i)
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
*****
*****
*****
*****
*********