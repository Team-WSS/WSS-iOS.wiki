## 🗂 Folder Structure

```swift
WSSiOS
├── App
├── Resource
│   ├── Assets.xcassets
│   ├── Constants
│   └── Extensions
├── Source
│   ├── Data
│   │   └── Repository
│   ├── Presentation
│   │   ├── Feature
│   │   │   ├── View
│   │   │   │   ├── View.swift
│   │   │   │   ├── AssistantView
│   │   │   │   └── Cell
│   │   │   ├── ViewController
│   │   │       └── ViewController.swift
│   │   │   ├── ViewModel
│   │   │   │   └── ViewModel.swift
├── Network
│   └── Service
└── Trash

```
<br>

## 📄 MARK 주석
> 아래 마크 주석을 기본으로 하되 필요없는 주석은 지운다. <br>
마크 주석 아래에 줄바꿈 하나를 둔다.

- **UIView**

```swift

//MARK: - Properties
   -> 일반 프로퍼티.

//MARK: - Components
   -> UI~~ 타입 프로퍼티

//MARK: - Life Cycle
   -> init

//MARK: - UI
   func setUI(): UI 컴포넌트의 속성 지정
   func setHierarchy(): UI 컴포넌트의 계층구조 설정
   func setLayout(): UI 컴포넌트의 레이아웃 제약사항 설정

//MARK: - Data
   -> 변경된 Data에 따른 변경사항을 적용

//MARK: - Custom Method
   -> 그외 추가 메서드
```

- **UIViewController**

```swift

//MARK: - Properties

//MARK: - Components

//MARK: - Life Cycle

//MARK: - UI

//MARK: - Bind
   -> delegate, cell register, VM의 OUTPUT 구독

//MARK: - Actions
   -> 유저 Interaction을 처리. VM의 INPUT 생성

//MARK: - Custom Method

```


- **ViewModel**

```swift

//MARK: - Properties

//MARK: - Life Cycle

//MARK: - Transform
  struct Input {}
  struct Output {}
  func transform(from input: Input, disposeBag: DisposeBag) -> Output
//MARK: - Bind
   -> delegate, cell register, VM의 OUTPUT 구독

아래는 extension에 작성
//MARK: - API

//MARK: - Custom Method

```