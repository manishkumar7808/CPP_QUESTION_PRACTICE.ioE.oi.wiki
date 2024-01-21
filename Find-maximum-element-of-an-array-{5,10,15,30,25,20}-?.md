 #include<iostream>
 using namespace std;
 
 int main()
{
  int n,max=0; // variable decleare kiye
  cout<<"Enter size of array";
  cin>>n;
  int arr[n];// arr ki size ke liye hmm ek n le liya
  for(int i=0;i<n;i++){
  	cin>>arr[i];// jaise jaise arr chlega waise waise data store hota rahega 
  	
  }	
  max=arr[0];
  for(int i=0;i<n;i++){
  	if(max<arr[i]){// condition hai max six=ze of arr 
  		max=arr[i];
	  }
  }
  cout<<"max value is=" <<max;
}

// output
Enter size of array6
5
10
15
30
25
20
max value is=30
