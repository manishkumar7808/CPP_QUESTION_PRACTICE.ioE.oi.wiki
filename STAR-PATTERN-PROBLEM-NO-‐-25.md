*********************STAR PATTERN PROBLEM NO ‐ 25*****************************
#include<iostream>
using namespace std;

int main()
{
	int i,j;
	for(i=1;i<=8;i++)
	{
		for(j=1;j<=8;j++)
		{
			if(j==i || j==9-i)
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

//OUTPUT

*      *
 *    *
  *  *
   **
   **
  *  *
 *    *
*      *