*********************** pascle's triangle**************************
#include<iostream>
using namespace std;

int main(){
	for(int i=1;i<=5;i++){
		int k=1;
		for(int j=1;j<=5;j++){
			if(j<=i){
			cout<<k;
			k=k*(i-j)/j	;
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
11 //1+1=2
121//1+2=3,2+1=3
1331//1+3=4,3+3=6,3+1=4
14641

isme add krke bich wala value nikalna hai .2,3,3,4,6,4.

//Note:-
//Pascal's Triangle is a triangular arrangement of numbers where each number
// is the sum of the two numbers directly above it. 