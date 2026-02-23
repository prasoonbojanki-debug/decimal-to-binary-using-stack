#include<stdio.h>
#define MAX 50
int stack[MAX];
int top=-1;
void push(int a){
	top++;
	stack[top]=a;
}
void print(){
	while(top!=-1){
		printf("%d",stack[top]);
		top--;
	}
}
int main(){
	int n;
	printf("enter the no you want in binary");
	scanf("%d",&n);
	while(n>0){
		int a=n%2;
		push(a);
		n=n/2;
	}
	print();
	return 0;
}
