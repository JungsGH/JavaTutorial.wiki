***
## 특징
- String 변수는 기본형 변수와 다르게 참조형 변수임
```
public class practice_8 {

	public static void main(String[] args) {
		String str1 = "hello";
		String str2 = "hello";
		// str1, str2는 같은 인스턴스 참조
		
		String str3 = new String("hello");
		String str4 = new String("hello");
		// new 연산자 이용시 메모리 할당
		
		if(str1 == str2)  // str1과 str2의 주소가 같은지 확인
			System.out.println("str1과 str2는 같은 레퍼런스입니다."); // true
		
		if(str1 == str3)	
			System.out.println("str1과 str3는 같은 레퍼런스입니다."); // false
		
		if(str3 == str4)	
			System.out.println("str3과 str4는 같은 레퍼런스입니다."); // false
	}

}
```

- 한번 생성되면 변하지 않음
```
String str = "hello";
System.out.println(str1.substring(3)); // "lo" 반환
System.out.println(str1); // "hello" 반환
```
***
## 함수
- String.equals()
> String 변수가 저장하는 문자열이 같은지 확인
> == 연잔자 사용 시 String 변수의 레퍼런스를 비교
```
public class StringExam {
    public static void main(String[] args) {
        String str1 = new String("Hello world");
        String str2 = new String("Hello world");
        
        if(str1 == str2){
            System.out.println("str1과 str2는 같은 인스턴스를 참조합니다."); // false
        }
        else{
            System.out.println("str1과 str2는 다른 인스턴스를 참조합니다."); // true
        }

        if( str1.equals(str2) ){
            System.out.println("str1과 str2는 같은 값을 가지고 있습니다."); // true
        }
        else{
            System.out.println("str1과 str2는 다른 값을 가지고 있습니다."); // false
        }
    }
}
```