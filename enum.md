***
## 열거형
- 특정 값만 가져야 할 대 열거형 사용
```
public class enumExam{
	public static final String MALE="MALE";
	public static final String FEMALE="FEMALE";

	public static void main(String[] args) {
                // 상수로 사용
		String gender1;
		gender1 = practice_8.MALE;
		gender1 = practice_8.FEMALE;

                // 열거형으로 사용
		Gender gender2;
		gender2 = Gender.MALE;
		gender2 = Gender.FEMALE;
		
	}
}

enum Gender{
	MALE, FEMALE;
}
```
위와 같이 Gender타입의 변수에는 MALE이나 FEMALE만 대입 가능