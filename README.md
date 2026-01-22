# Array-of-10-integers-verify-array-of-not-using-linear-search
#include<iostream.h>
#include<conio.h>
void main(){
clrscr();
int arr[10]=(23,45,12,78,34,89,56,10,67,90);
int num, i, found=0;
cout<<"enter a number to search:";
cin>>num:
for(i=0;i<10;i++){
if (arr[i]==num){
found=1:
break;
}
}
if (found==1){
cout<<"\n the number"<<num<<"is found in the array:";
}else{
cout<<"\n the number"<<num<<"is found not in the array:";
}
getch();
}
