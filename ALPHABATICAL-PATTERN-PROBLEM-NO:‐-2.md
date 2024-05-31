*******************ALPHABATICAL PATTERN PROBLEM NO:‐ 2********************

	#include<iostream>
	using namespace std;
	
	int main()
	{
		//int c=1; // agar number pritnt krana ho to
	char c='A'; // agar alphabate print krana ho to
		for(int i=1;i<=5;i++){
			for(int j=1;j<=5;j++){
				if(j<=i){
					
					cout<<c;
					c++;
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
*** number
//1
//23
//456
//78910
//1112131415

*** alphabate
A
BC
DEF
GHIJ
KLMNO