## Method

***
- 메소드(Method) = 함수(Function)
- 유지보수가 쉬운 애플리케이션을 만들기 위한 기법
***
***
- 메소드 사용의 장점
> 1. 재활용 가능
> 1. 코드량이 줄어듬
> 1. 유지보수에 유리
***
- CALL BY VALUE vs CALL BY REFERENCE

```
class ReferenceTypeExam {

    public void addOne(int value) {
        value++;
    }
    
    public void addOne(int[] arr) {
        for(int i = 0; i < arr.length; i++){
            arr[i] ++;
        }

    public static void main(String []args) {
        ReferenceTypeExam exam = new ReferenceTypeExam();
        
        //기본형 변수 value1을 addOne에 전달합니다.
        int value = 10;
        exam.addOne(value);
        System.out.println("기본형 변수의 값을 다른 메소드에서 변경한 결과: " + value);
        
        //참조형 변수 arr을 addOne에 전달합니다.
        int []arr = {10};
        exam.addOne(arr);
        System.out.println("참조형 변수의 값을 다른 메소드에서 변경한 결과: " + arr[0]);
    }
    
    
   
    }
}
```
기본형 타입 : 다른 메소드에 매개변수로 전달될때, 10이라는 값이 그대로 전달 (value = 10)  
참조형 타입 : 다른 메소드에 매개변수로 전달될때, 변수의 주소가 전달 (arr[0] = 11)
***