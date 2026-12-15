#include<stdio.h>
int main()
{
int n,first,last;
printf("Enter a number:");
scanf("%d",&n);
last=n%10;
first=n;
while(first>=10)
{
    first=first/10;
}
printf("First digit=%d\n",first);
printf("Last digit=%d",last);
return 0;
} 

output:
  Enter a number:10203
  First digit=1
  Last digit=3
