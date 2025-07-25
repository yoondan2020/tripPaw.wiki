## ❓초기 데이터가 꼭 필요한가요?

TripPaw는 장소, 여행 템플릿, 도장, 뱃지 등 **기초 데이터가 있어야만 정상적으로 작동**하는 서비스입니다.

하지만 처음 실행 시 이 데이터들은 자동으로 들어가지 않기 때문에, **초기화 명령어로 직접 삽입**해주셔야 합니다.

> 이 과정을 건너뛰면 화면이 비어 있거나 기능이 작동하지 않을 수 있습니다.
> 

<br />
<br />


## 🛠️ 초기화 방법 개요

TripPaw는 `--initAll` 옵션을 주었을 때만 초기화를 실행합니다.

```
[INIT] === 초기화 순차 실행 시작 ===

→ 뱃지
→ 템플릿
→ 장소 (여기서 약 4시간 소요)
→ 도장

[INIT] === 초기화 완료 ===
```

> ⚠️ 옵션을 넣지 않으면 아무 데이터도 삽입되지 않습니다.


<br /><br />

## ✅ Maven으로 실행 할 경우

### 📦 1. 프로젝트 루트 체크

터미널에서 아래와 같이 **`pom.xml`, `mvnw`, `src/` 폴더**가 보여야 합니다:

```bash
ls

pom.xml
mvnw
mvnw.cmd
src/
```

### ▶️ 2. 실행 명령 (초기 데이터 삽입)

```bash
./mvnw spring-boot:run -Dspring-boot.run.arguments=--initAl
```

> 윈도우에서는 `./mvnw` 대신 `mvnw` 로 쓰셔도 됩니다:
> 

```java
mvnw spring-boot:run -Dspring-boot.run.arguments=--initAll
```

💡 위 명령어를 입력하면, **초기 데이터가 순서대로 삽입** 되며 아래와 같은 로그가 출력됩니다:

```java
[INIT] === 초기화 순차 실행 시작 ===
   ( 로그 생략)
[INIT] === 초기화 완료 ===
```

<br /><br />

## ✅ JAR 파일로 실행할 경우

### 1. 프로젝트를 빌드합니다.

```java
mvn clean package
```

### 2. 빌드된 jar 파일을 실행합니다.

```java
java -jar TripPaw-0.0.1-SNAPSHOT.jar \
  --spring.config.location=file:/home/ubuntu/config/application-prod.properties \
  --spring.profiles.active=prod \
  --initAll
```

`--initAll` 옵션은 jar 실행 뒤에 반드시 붙여야 초기화가 실행됩니다.

<br /><br />

## ✅ IntelliJ에서 실행할 경우

1. 상단 메뉴 → **Run → Edit Configurations** 클릭
2. **Application → main 클래스(trippaw)** 항목 선택
3. 아래 위치에 `-initAll` 입력:

```java
Program arguments: --initAll
```

4. 저장 후 실행 (Shift + F10)

<br /><br />

# 🕓 장소 초기화는 시간이 오래 걸립니다

TripPaw의 장소 데이터는 **공공데이터 API를 통해 장소 정보를 삽입** 하는 구조입니다.

이 때문에 **장소 초기화 단계는 최대 4시간까지 소요**될 수 있습니다.

### ⚠️ 

- 장소 초기화 단계에서는 콘솔에 로그가 많이 나오지 않더라도, 실제로는 삽입이 계속 진행되고 있습니다.
- 콘솔이 멈춘 것처럼 보여도 **앱이 중단된 게 아닙니다.**
- **절대 강제 종료하거나 중간에 터미널을 닫지 마십시오.**

> 팁: 필요하면 PlaceApiService 내부에 중간 진행 로그를 찍어볼 수도 있습니다.
> 

<br /><br />

## ❗ 참고사항 
📢  --initAll 옵션이 없으면 데이터는 삽입되지 않습니다.

📑 실행 순서: 뱃지 → 템플릿 → 장소 → 도장

🚨 각 initializer는 순차적으로 실행되며, **순서가 바뀌면 의존 관계 문제가 발생**할 수 있습니다.


📌 **주의**

- 초기 데이터를 여러 번 넣을 수 없도록 중복 체크가 되어 있으니, **한 번만 실행**하시면 됩니다.
- 데이터 리셋이 필요하면 DB를 drop하거나 별도의 옵션을 따로 추가하세요.

<br /><br />

# 🚨 재실행 시 주의 사항

## 🔁 이후 재실행할 때는 --initAll 옵션 없이 실행해도 됩니다

- `-initAll` 옵션은 **초기 데이터가 없는 상태에서만 실행하면 됩니다.**
- 장소, 템플릿, 뱃지, 도장 데이터가 DB에 이미 들어있다면:

```java
./mvnw spring-boot:run
```

이렇게 옵션 없이 실행하셔도 앱은 정상 동작합니다.

## ⚠️ 만약 `--initAll`을 다시 실행하면,

- DB에는 중복 삽입은 발생하지 않지만
- **장소 데이터를 다시 불러오는 데 최대 4시간이 걸립니다.**
- 따라서 **이미 데이터가 있는 경우에는 옵션 없이 실행**하는 것을 권장합니다.
- 테스트 기준 장소 데이터는 약 1,500개 정도입니다.



[⏪ ReadMe로 돌아가기](https://github.com/syeon279/tripPaw?tab=readme-ov-file#%EC%9D%B4%EC%9A%A9-%EA%B0%80%EC%9D%B4%EB%93%9C)