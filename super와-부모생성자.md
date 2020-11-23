***
## Super()
- 부모의 생성자를 의미
- 임의로 호출 x 시, 부모 class의 기본 생성자가 자동으로 호출

***
## 생성자 테스트
```
class Car {
	public Car() {
		System.out.println("Car의 기본 생성자 입니다.");
	}
}

class Truck extends Car {
	public Truck() {
		System.out.println("Truck의 기본 생성자 입니다.");
	}
}


public class practice_9 {
	public static void main(String[] args) {
		Truck c = new Truck();
	}

}

// result : Car의 기본생성자 입니다.
            Bus의 기본생성자 입니다.
```
- Bus객체가 메모리에 올라갈때 부모인 Car도 함께 메모리에 적재

***
## 부모의 기본생성자가 아닌 다른 생성자 호출

```
class Car {
	public Car(String name) {
		System.out.println("Car의 기본 생성자 입니다.");
	}
}

class Truck extends Car {
	public Truck() {
		super("소방차");
		System.out.println("Truck의 기본 생성자 입니다.");
	}
}


public class practice_9 {
	public static void main(String[] args) {
		Truck c = new Truck();	
	}
}
```
- super() x 시 : 부모(Car)가 기본생성자가 없기 때문에 컴파일 오류