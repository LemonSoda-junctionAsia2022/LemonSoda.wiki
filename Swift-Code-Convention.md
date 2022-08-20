# Code Layout

## 빈 줄

- 빈 줄에는 공백이 포함되지 않도록 한다.
- 모든 파일은 빈 줄로 끝나도록 한다.
- `// MARK: -` 구문 위와 아래에는 공백이 필요하다.

```swift

// MARK: - Layout

override func layoutSubview() {
    // doSomething
}

// MARK: - Actions

override func menuButtonDidTap() {
    // doSomething
}
```

## import

# 네이밍

## 클래스

- 클래스 이름에는 `PascalCase(UpperCamelCase)`를 사용한다.
- 클래스 이름에는 접두사(prefix)를 붙이지 않는다.

## 함수

- 함수 이름에는 `camelCase(lowerCamelCase)`를 사용한다.
- 함수 이름 앞에는 `get`, `set`을 사용하지 않는다.
- Action 함수의 네이밍은 '동사 + 목적어'의 형태를 사용한다.
  - `request`는 에러가 발생하거나, 실패할 수 있는 비동기 작업에 사용한다.
  - `fetch`는 요청이 실패하지 않고 결과를 바로 반환할 때 사용합니다.

- Event-Handling 함수의 경우 (조동사 + 동사원형)으로 시작한다. 주어는 유추 가능하다면 생략 가능하다.
  - `will`은 특정 행위가 일어나기 직전을 의미한다.
  - `did`는 특정 행위가 일어난 직후를 의미한다.


## 변수 및 상수

- 변수 및 상수의 이름에는 `camelCase(lowerCamelCase)`를 사용한다.

- 변수를 정의할 때, 변수의 타입이 명확하다면 생략한다.

✅ Preferred

```swift
var number = 0
```

❌ Not Preferred

```swift
var number: Int = 0
```

- Sequential Type에는 각 Sequential Type에 맞는 접미어를 사용한다.

✅ Preferred

```swift
var categoryArray: [String]
var userDictionary: [String: Int]
var person: Person
var isShowing: Bool
```

❌ Not Preferred

```swift
var category: [String]
var show: Bool
```



## 열거형

- enum의 이름에는 `PascalCase(UpperCamelCase)`를 사용한다.
- enum의 각 case에는 `camelCase(lowerCamelCase)`를 사용한다.

```swift
enum Color {
    case red
    case green
    case blue
}
```

## 타입

- `Array<T>`와 `Dictionary<T: U>`보다는 `[T]`, `[T: U]`를 사용한다.

✅ Preferred

```swift
var messages: [String]?
var names: [Int: String]?
```

❌ Not Preferred

```swift
var messages: Array<String>?
var names: Dictionary<Int: String>?
```

# 주석

- 주석 내용을 입력할 때에는 `//` 뒤에 공백을 한 칸 입력한다.
- `MARK: -`를 사용해서 연관된 코드를 구분짓고, `MARK: -` 구문 위와 아래에 공백을 넣는다.

```swift
// MARK: - Init

override init(frame: CGRect) {
    // doSomething()
}

deinit {
    // doSomething()
}

// MARK: - Layout

override func layoutSubviews() {
    // doSomething()
}

// MARK: - Actions

override func menuButtonDidTap() {
    // doSomething()
}
```

# 프로그래밍 권장사항

- 프로토콜을 적용할 때에는 extension을 만들어서 관련된 메서드를 모아둔다.

✅ Preferred

```swift
final class MyViewController: UIViewController {
    // ...
}

// MARK: - UITableViewDataSource

extension MyViewController: UITableViewDataSource {
    // ...
}

// MARK: - UITableViewDelegate

extension MyViewController: UITableViewDelegate {
    // ...
}
```

❌ Not Preferred

```swift
final class MyViewController: UIViewController, UITableViewDataSource, UITableViewDelegate {
    // ...
}
```

