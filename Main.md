# 안드로이드 스튜디오

## 안드로이드 스튜디오01
* 자바 개발도구설치 -JDK(JAVA SE)
* 안드로이드 SDK 설치(JAVA EE)
* 에뮬레이터 설치
* **activity_main.xml**: 앱의 레이아웃 즉 화면 구성을 담당하는 파일
* **MainActivity.java**: xml에 배치된 위젯들의 기능을 구현하는 파일
* **오버로딩**: 같은 이름의 메서드를 여러 개 정의하되, 매개변수의 개수나 타입이 다름. 컴파일 타임에 결정됨.
* **오버라이딩**: 부모 클래스의 메서드를 자식 클래스에서 재정의하되, 메서드 이름과 매개변수 목록이 같음. 런타임에 어떤 메소드가 호출될지 결정됨.
* **< />**: 태그인데 태그는 열면(열린 태그) 닫는다(닫힌 태그).
* **xmlns(xml namespace)**: xmlns:<name> = <'url'>
* **activity_main.xml**: 저장 위치는 res > layout 폴더
* **MainActivity.java**: 저장 위치는 java > myapplication

***

## 안드로이드 스튜디오02
* **Button**: 이벤트 발생. 메세지 전송 또는 화면 전환 등 어떤 동작을 구현한다. 
-> 리스너 Listener라는 이름의 인터페이스를 제공. Button을 생성한 후에 onClickListener를 구현하고 각 이벤트 처리 
1. > **button.setOnClickListener(new View.OnClickcListener(){}**
* **scaleType**: "fitXY": 가로 세로 크기를 화면에 맞춘다.
* **centerCrop**: 중앙에 맞추고 자른다.
* **함수/메소드**: 클래스 내부에 정의됨. 
1. > **접근 제어자**: public, private, protected, default 등이 있음. 
2. > **반환 타입**: 메소드가 호출 후 반환하는 값의 타입을 지정함. void를 사용하면 반환 값이 없음.
* **클래스/인터페이스**: 클래스는 객체의 상태(속성)와 행동(메소드)을 정의함. 인터페이스는 클래스가 구현해야 하는 메소드의 집합을 정의함. 인터페이스는 다중 상속을 지원하며, 클래스가 인터페이스를 구현하면 인터페이스에서 정의된 메소드를 반드시 구현해야 함.
* **선언/정의/호출**: 
1. > 선언: 변수, 메서드, 클래스 등을 사용할 수 있도록 이름과 타입을 알려주는 과정
2. > 정의: 변수나 메서드, 클래스 등의 구체적인 내용을 구현하는 과정
3. > 호출: 정의된 메서드나 변수 등을 실제로 사용하는 과정
* **변수**: 데이터를 저장할 수 있는 메모리 공간을 의미함. 변수는 데이터의 타입과 이름을 가지며, 데이터를 저장하고 조작하는 데 사용됨.

***

## 안드로이드 스튜디오03
* **new**: 자바에서 객체를 생성할 때 사용하는 키워드임. 객체는 클래스의 인스턴스이며, new 연산자를 통해 메모리에 할당하고 초기화할 수 있음.
* 자바에서 객체가 아닌 것은? 기본 타입(primitive types)과 상수들임. 객체와는 다르게 이들은 메모리에서 직접 값을 가지며, 객체의 특성과 관련된 메서드나 상태를 가지지 않음.
* **로그(log)클래스**: Log.e/Log.w/Log.i/Log.d/
* 클래스를 구성하는 것들은? 멤버변수(필드), 멤버함수(메소드)
* **static**이라는 키워드가 붙으면? 클래스의 인스턴스가 아닌 클래스 자체에 속하는 필드, 메서드, 블록 등을 정의할 때 사용됨.
* 콜백함수? 특정 이벤트가 발생하거나 작업이 완료되었을 때 호출되는 함수
* 4가지 상태: 실행(active), 일시정지(Pause), 정지(stop), 불실행(Inactive) --> onCreate(), onStart(), onRestart, onResume(), onPause(), onStop(), onDestroy()

***

## 안드로이드 스튜디오04
* 액티비티 전환: 안드로이드 애플리케이션에서 사용자가 다른 화면(액티비티)으로 이동할 때 발생하는 과정.
* Intent클래스: 액티비티, 서비스, 브로드캐스트 리시버 등 안드로이드의 다양한 컴포넌트 간에 데이터를 전달하고 작업을 시작하는 데 사용
1. > // 인텐트 객체 생성
2. > Intent intent = new Intent(FirstScreen.this, SecondScreen.class);
3. > // 새로운 화면 생성요청
4. > startActivity(intent);
* 바로가기: Intent.FLAG_ACTIVITY_CLEAR_TOP
* 데이터 전달: putExtra("key", value);
* Application class: 모든 Activity들은 Application에 언제든 접근 가능. 공통된 데이터를 여기에 저장, 로그인, DB정보, 네트워크 소켓, android.app.Application Class를 상속받아서 사용한다. 
1. > MyApplication myApplication = (MyApplication) getApplicationContext();
1. > onCreate(); onLowMemory(); onConfigurationChanged()
* Getter, Setter: 

***

## 안드로이드 스튜디오05
* progressBar -> 불확정 모드: 정확한 수치나 범위를 계산 못하는 경우, 확정 모드: 진행 중인 상황을 정확히 수치로 표현되는 경우
* 쓰레드(thread): 또 다른 하나의 실행 단위
* 프로세스: 실행 프로그램
* 프로세스안에 쓰레드가 실행된다.
* 멀티 프로세스와 멀티 쓰레드의 차이는? 프로세스는 독립된 메모리 공간을 할당받고 쓰레드는 스택영역만 다른 공간으로 할당 받고 나머지 영역은 공유한다. 공유자원에 동시에 접근하면 문제가 발생된다.-> 동기화를 통해서 해결한다.(뮤텍스, 세마포어)