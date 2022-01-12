# C語言標準函式庫 不是原創
## 複製來源
* memcpy() 
```
#include <stdio.h>
#include <string.h>

int main ()
{
   const char src[50] = "http://www.gitbook.net/html";
   char dest[50];

   printf("Before memcpy dest = %s", dest);
   memcpy(dest, src, strlen(src)+1);
   printf("After memcpy dest = %s", dest);
   
   return(0);
}
```
* assert()
```
#include <assert.h>
#include <stdio.h>

int main()
{
   int a;
   char str[50];
	 
   printf("Enter an integer value: ");
   scanf("%d", &a);
   assert(a >= 10);
   printf("Integer entered is %d", a);
    
   printf("Enter string: ");
   scanf("%s", &str);
   assert(str != NULL);
   printf("String entered is: %s", str);
	
   return(0);
}
```
* snprintf()
```
#include <stdio.h>
#include <math.h>

int main()
{
   char str[80];

   sprintf(str, "Value of Pi = %f", M_PI);
   puts(str);
   
   return(0);
}
```

***
# 資料來源
* memcpy():http://tw.gitbook.net/c_standard_library/c_function_memcpy.html
* assert():http://tw.gitbook.net/c_standard_library/c_macro_assert.html
* snprintf():http://tw.gitbook.net/c_standard_library/c_function_sprintf.html

***
# ALU 證明
![](https://github.com/derek120432/co110a/blob/master/week1%E5%9C%96/%E5%B0%8F%E4%BD%9C%E6%A5%ADALU_iOS.jpg)