안드로이드 개발을 할 때 기본적으로 지켜야할 스타일 가이드입니다.

### 기본 설정

안드로이드 스튜디오에서 기본적인 코드 스타일을 설정 해줘야 합니다.

#### 스타일 가이드 설정

1. local-community 프로젝트를 연다.
2. Preferences -> Editor -> Code Style -> Kotlin 경로로 들어간다.
3. 오른쪽 위에 `Set from...` 이라는 글씨를 클릭하고, `Kotlin style guide`를 선택한다.
4. `Wrapping and Braces` 탭을 선택하고 `Hard wrap at`을 120으로 설정한다.
5. `Apply`나 `OK` 버튼을 눌러서 적용한다.

#### 커밋 설정

1. Preferences -> Version Control -> Commit 경로로 들어간다.
2. 맨 아래에 `Berfore Commit`이라는 부분이 있는데, 여기서 `Update copyright`를 제외하고 모두 체크한다.
3. `Apply`나 `OK` 버튼을 눌러서 적용한다.

### 코딩 컨벤션

반드시 지켜야 할 몇가지 컨벤션입니다.

> _그 전에 알아둬야 할 것_
>
> - camelCase
> - PascalCase
> - snake_case
> - CONSTANT_CASE

#### 네이밍

우선 네이밍을 할 때 모두가 아는 것이 아니면 줄이지 않도록 합니다.  
예) button -> btn (허용), response -> res (X)

- **파일명, 클래스 이름 : PascalCase**
- **함수 이름 : camelCase**  
  웬만하면 그 함수가 하는 일을 이름만 보고 유추할 수 있는 이름으로 하는 것이 좋습니다.  
  fun validation (x)  
  fun isValid (o)  
  fun checkValidation (o)
- **변수, 필드 등 val, var로 시작하는 것 : camelCase**
- **상수(const가 붙는 것) : CONSTANT_CASE**

### 그 외 몇 가지 규칙

1. **TODO 활용하기**  
   개발을 하다보면 여기에 구현해야할 것이 있긴한데 지금 하기엔 힘들 때가 있습니다.  
   그럴 때 주석으로 `// Todo : 여기에 무언가 하기` 이런식으로 쓰면 이 주석이 강조 되고 TODO 탭에서 한번에 확인할 수도 있답니다.
   ![](./images/todo.png)
   ![](./images/todo_tab.png)

### 코드를 잘 짜기 위한 몇 가지 팁

다른 사람이 봤을 때 소설처럼 읽히고, 효율적인 코드를 짜는 것이 좋습니다.  
이를 위해 몇가지 팁을 소개합니다.

1. **주석이 필요 없는 코드를 짜도록 노력합니다.**  
   주석이 필요하다는 것은 코드만 읽고는 이해 하기 어렵다는 뜻입니다.  
   다른 사람이 코드를 봤을 때 코드만으로 이해가 되도록 짜는 것이 좋습니다.  
   주석은 몇 가지 꼭 필요한 상황에만 쓰도록 합니다. [참고](https://zeddios.tistory.com/424)
2. **반복되는 코드나 너무 긴 코드는 함수로 만듭니다.**  
   함수만 잘 만들어도 코드는 읽기 쉬워집니다.  
   특히 `onCreate`에 코드를 몰아넣지 맙시다.
