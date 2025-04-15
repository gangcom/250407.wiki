1. Welcome to the 250407 wiki!
# 첫 번째 함수 연습

# 두 번째 함수 연습

# 복습 

# 본 수업
## pointer란 ?
* pointer는 단순한 데이터{ex) 정수, 실수 등}가 아니라 다른 변수나 데이터의 메모리 주소를 저장하는 변수이다. 
* ex)
```c
#include <stdio.h>

int main() {
    int a = 10;      // 정수형 변수 a에 10 저장
    int *p = &a;     // 포인터 변수 p에 a의 주소를 저장

    printf("a의 값: %d\n", a);          // a의 실제 값 출력 (10)
    printf("포인터 p가 가리키는 값: %d\n", *p);  // p가 가리키는 메모리의 값 출력 (10)

    return 0;
}
```
int *p = &a;에서 포인터 p는 변수 a의 주소를 저장하고, &연산자는 변수의 주소를 가져온다. (& 연산자는 **주소 연산자**로 변수의 메모리 주소를 가져옴) 
* **즉, &a는 a의 메모리 주소를 반환하고 이를 p에 저장한다**
## 수업 코딩
```c
int main()
{
	int n = 10;
	int k = n;

	n = 100; 
	
	printf("%d %d\n", n, k); //100 10
}
```
값 복사 (value copy)
* 고급 
```c

#include  <stdio.h>

int main()
{
	int n = 10;
	int* k = &n; 

	//n = 100;

	printf("%d %d\n", n, *k);
}
```
k는 &n의 메모리 주소로 n의 값이 나온다. 
* 만약 //n = 100;에서 주석을 빼면 n의 값 100, *k의 값 100 나온다. (n의 값이 초기화 됨.)
***
* 심화 1
```c
#include  <stdio.h>

int main()
{
	char c = 10;
	double d = 5.6;

	char* p1 = &c;
	double* p2 = &d;

	printf("%d %g\n", c, d);
	printf("%d %g\n", p1, p2);// 이러면 안됨.
}
```
결과는 의미 없는 수로 출력 된다. 
* p1과 p2는 각각 char*와 double*타입의 포인터 변수.
* 심화 2
```c
#include  <stdio.h>

int main()
{
	char c = 10;
	double d = 5.6;

	char* p1 = &c;
	double* p2 = &d;

	printf("%d %g\n", c, d);
	printf("%p %p\n", p1, p2);
	printf("%p %p\n", &c, &d); // p1,p2는 주소를 가르킴. (주소 앞에 * 붙을 수 있음)
}
 ```
하지만 이런 경우엔 가능하다.
* printf("%p %p\n", p1, p2);에서 p1과 p2는 c와 d의 메모리 주소이기에 출력이 가능하다 
* printf("%p %p\n", &c, &d);에서 &c와 &d는 c와 d가 저장한 메모리 주소를 직접 가져온다.
* 만약 printf("%d\n", *p1);와 printf("%g\n", *p2);라면 주소 앞에 * 를 붙여서 그 주소의 저장된 값을 가져온다.
```c
#include  <stdio.h>

int main()
{
	char c = 10;
	double d = 5.6;

	char* p1 = &c; 
	double* p2 = &d;

	printf("%d %g\n", c, d);
	printf("%d %g\n", *p1, *p2); // p1,p2는 주소를 가르킴 (주소 앞에 * 붙을 수 있음)
	printf("%d %g\n", *&c, *&d); 
}
```
*&c와 *&d는 먼저 & 연산자로 주소를 가져오고, 그 주소에 * 로 역참조로 원래 변수의 값을 얻게 된다.
* 즉, 이는 결국 c와 d의 값을 그대로 나타내는 표현
* 심화 3
```c
#include  <stdio.h>

int main()
{
	int n = 10;
	int* p = &n; //n의 주소를 p에 저장
	int** pp = &p; //n의 주소를 pp에 저장

	printf("%d %d %d\n", n, *p, **pp);
	printf("%p %p %p\n", &n, &*p, &**pp);
	printf("%p %p %p\n", &n, p, *pp); //n의 주소와 p가 가르키는 주소의 값과 pp가 가르키는 주소의 값
}
```