#include <iostream>
using namespace std;

int main(){
	int n1=0,n2=1,n3,i;
	cout<<n1<<n2;
	for(i=1;i<=10;i++)
{

        n3=n1+n2;
        n1=n2;
        n2=n3;
        cout<<n3;
    }
}

//output

01123581321345589


// ** USER SE INPUT LENE KE LIYE ** 

#include <iostream>
using namespace std;

int main(){
	int n1=0,n2=1,n3,i,n;
	cout<<"Enter the number upto  which you want to itesrte"<<endl;
	cin>>n;
	cout<<n1<<n2;
	for(i=1;i<=n;i++)
{

        n3=n1+n2;
        n1=n2;
        n2=n3;
        cout<<n3;
    }
}

//output

Enter the number upto  which you want to itesrt
98715972584418167651094617711286574636875025121393


NOTE:-
     FIBONACCI SERIES:-Yah ek aisa series hota hai ki jisme starting ke two digits
         ko add krene pe 3rd number milta hai 
    EXAMPLE:- 011235813
              means 0+1=1
              here 0 is 1st number ,1 is 2nd number and = 1 is 3rd number.




