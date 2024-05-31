*******************************PRINT REVERSE OF  ARRAY********************
	#include<iostream>
	using namespace std;
	
	int main()
{
	int arr[]={5,10,15,20,25};
	int length=sizeof(arr)/sizeof(arr[0]);
	for(int i=length-1;i>=0;i--){
		cout<<arr[i]<<" ";
	}
}
//output
 endl likhe to is tarah se print hua 
25
20
15
10
5
" " space diye to is tarah se ek line me print hua 
25 20 15 10 5