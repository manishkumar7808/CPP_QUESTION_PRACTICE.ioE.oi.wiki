***********************STAR PATTERN PROBLEM NO ‐ 35*************************
#include<iostream>
using namespace std;

int main()
{
	int i,j;
	for(i=1;i<=9;i++)
	{
	
		for(j=1;j<=9;j++)
		{
			if(j==5 || i==5 || j==i || j==10-i)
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
*   *   *
 *  *  *
  * * *
   ***
*********
   ***
  * * *
 *  *  *
*   *   *
