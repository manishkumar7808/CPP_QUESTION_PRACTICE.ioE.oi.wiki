*************************************STAR PATTERN PROBLEM NO - 12***************************************************************

#include<iostream>
using namespace std;

int main()
{
	int i,j,k;
	for(i=1;i<=9;i++)
	{
		for(j=1;j<=5;j++)
		{
			if(j<=i && j<=10-i )
			{
				cout<<j;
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
1
12
123
1234
12345
1234
123
12
1