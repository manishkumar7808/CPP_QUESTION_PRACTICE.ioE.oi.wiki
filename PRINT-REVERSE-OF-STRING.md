****************************PRINT REVERSE OF STRING*******************
// By direct method

#include<iostream>
#include<string.h>
using namespace std;

int main(){
	 char str[]="Manish";
	 cout<<strrev(str);

// by iteration method

}
//output
hsinaM

// By iteration method

#include<iostream>
#include<string.h>
using namespace std;

int main(){
	 char str[]="Manish";
int length=strlen(str);
for(int i=length-1;i>=0;i--){
	cout<<str[i];
}

}
//output
hsinaM