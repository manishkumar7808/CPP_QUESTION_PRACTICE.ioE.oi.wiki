************************STAR PATTERN PROBLEM NO ‐ 34*****************************
#include<iostream>
using namespace std;

int main()
{
	int i,j,k=0;
	for(i=1;i<=9;i++)
	{
		i<=5?k++:k--;
		for(j=1;j<=9;j++)
		{
			if(j==5 || i==5 || j==4+k || j==6-k)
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
   ***
  * * *
 *  *  *
*********
 *  *  *
  * * *
   ***
    *