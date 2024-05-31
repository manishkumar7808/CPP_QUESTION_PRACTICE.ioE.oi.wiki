*********************** anagram program *******************************

#include<iostream>
#include<bits/stdc++.h>
using namespace std;

int main(){
	string s1="uma";
	string s2="maus";
	int length1=s1.length();
	int length2=s2.length();
	if(length1==length2){
		sort(s1.begin(),s1.end());
		sort(s2.begin(),s2.end());
		if(s1==s2){
			cout<<"both are in Anagram"<<endl;
		}
		else
		{
			cout<<"both are not in Anagram"<<endl;
		}
	  } 
	  else
	  {
	  cout<<"both are not  Anagram"<<endl;	
	  }
	}
	//output
//	both are in Anagram // when s1 is"uma"s2 is"mau" result anagram
//  both are not  Anagram// when s1 is"uma"s2 is"maus" result anagram


**# **Note**:-**_
two string are said to be in anagrams if:-

-> they have same length
-> they have equal number of characters with different order
-> one String can be formed from another string 
example:- s1->angle and s2-> angel.