#include <iostream>
using namespace std;
int main()
{
	int n,max=0; //declear variable
	cout<<"enter size of array";
	cin>>n;
	int arr[n] ;// size of an array is n
	for(int i=0;i<n;i++){
		cin>>arr[i];
		
	}
	max=arr[0];
	for(int i=0;i<n;i++){
		if(max<arr[i]){
			if(max<arr[i]){
				max=arr[i];
			}
		}
		cout<<"max value is "<<max;
	}
}

//output
enter size of array 5
5
10
15
20
25
max value is 5max value is 10max value is 15max 
value is 20max value is 25.