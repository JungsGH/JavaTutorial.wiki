## 데이터 형 변환

***
아래는 자동 형 변환이 일어나는 규칙이다.
***

```
byte -> short -> int -> long -> float -> double 
        char
```

***
byte타입은 short가 될 수 있지만, short는 byte타입이 될 수 없음
***

```
int a = 3;
float b = 1.0F;
double c = a + b;
```
***
- 위 코드에서 a는 float형으로 변환 (3.0F)
- a + b == 3.0F + 1.0F = 4.0F
- c는 double형이기 때문에 float형을 담을 수 있음  
***