# Android 개발 7주차 강의노트
## Jetpack Compose로 현대적 UI 구현하기

**날짜:** 2025년 9월 21일  
**강의 목표:** 선언형 UI 패러다임 이해와 Compose를 활용한 현대적 Android UI 개발

---

## 📱 수업 개요

### 이번 주 학습 내용
- **Jetpack Compose 기초**: 선언형 UI 패러다임과 핵심 개념
- **State 관리**: StateFlow, UiState 패턴, State hoisting
- **Composable 함수**: UI 컴포넌트 작성과 재사용
- **Navigation Compose**: 타입 안전한 화면 전환
- **Dependency Injection**: Hilt와 Compose 통합
- **Room Database**: Compose와 Room 연동

### 수업 구성
1. **실무이론 (10분)**: 선언형 UI 패러다임과 Compose 아키텍처
2. **과제이론 (20분)**: Todo 앱을 Compose + Room + Hilt로 구현
3. **과제피드백 (20분)**: 흔한 실수와 최적화 방법
4. **Q&A (10분)**: 질의응답

---

## 📂 프로젝트 구조

```
Week7ComposeTodo/
├── app/
│   ├── src/main/java/com/example/week7composetodo/
│   │   ├── TodoApplication.kt         ← Hilt Application
│   │   ├── MainActivity.kt            ← 단일 Activity
│   │   ├── navigation/
│   │   │   └── TodoNavigation.kt     ← Navigation 설정
│   │   ├── ui/
│   │   │   ├── screen/
│   │   │   │   ├── TodoListScreen.kt    ← 목록 화면
│   │   │   │   └── TodoDetailScreen.kt  ← 상세/편집 화면
│   │   │   ├── component/
│   │   │   │   ├── TodoItem.kt          ← Todo 아이템
│   │   │   │   ├── TodoFilterBar.kt     ← 필터 바
│   │   │   │   ├── TodoInputField.kt    ← 입력 필드
│   │   │   │   └── EmptyStateView.kt    ← 빈 상태 뷰
│   │   │   ├── state/
│   │   │   │   └── UiState.kt           ← UI 상태 관리
│   │   │   └── theme/
│   │   │       ├── Color.kt
│   │   │       ├── Type.kt
│   │   │       └── Theme.kt
│   │   ├── data/
│   │   │   ├── Todo.kt                ← Room Entity
│   │   │   ├── TodoDao.kt             ← Room DAO
│   │   │   ├── TodoDatabase.kt        ← Room Database
│   │   │   └── TodoRepository.kt      ← Repository
│   │   ├── di/
│   │   │   └── DatabaseModule.kt      ← Hilt Module
│   │   └── viewmodel/
│   │       └── TodoViewModel.kt       ← ViewModel
│   └── build.gradle.kts
└── build.gradle.kts
```

---

## 🎨 1. 실무이론 (10분)

### 1.1 선언형 vs 명령형 UI

#### 명령형 (기존 View 시스템)
```kotlin
// XML에서 UI 정의
<TextView android:id="@+id/textView" />

// Kotlin에서 상태 변경
binding.textView.text = "Hello"
binding.textView.visibility = View.GONE
```

#### 선언형 (Compose)
```kotlin
// UI가 상태의 함수
@Composable
fun Greeting(name: String, isVisible: Boolean) {
    if (isVisible) {
        Text(text = "Hello $name")
    }
}
```

### 1.2 Compose 핵심 개념

#### Composable 함수
- `@Composable` 어노테이션으로 선언
- UI를 생성하고 설명하는 함수
- 부작용(side-effect) 없이 순수하게 작성

#### Recomposition
- State 변경 시 자동으로 UI 재구성
- 효율적인 부분 업데이트
- 스마트 리컴포지션으로 성능 최적화

#### State 관리 패턴
- **StateFlow**: 반응형 데이터 스트림
- **UiState**: UI 상태를 나타내는 sealed class
- **State Hoisting**: 상태를 상위로 끌어올려 관리

### 1.3 Modern Android 아키텍처

#### MVVM + Repository 패턴
- **View (Compose UI)**: 선언형 UI 컴포넌트
- **ViewModel**: 비즈니스 로직과 상태 관리
- **Repository**: 데이터 소스 추상화
- **Room Database**: 로컬 데이터 저장소

#### Dependency Injection (Hilt)
- ViewModel 자동 주입
- Repository와 Database 생명주기 관리
- 테스트 용이성 향상

---

## 📝 2. 과제이론 (20분)

### 2.1 프로젝트 설정

#### 주요 Dependencies (build.gradle.kts)
- **Compose BOM**: 버전 일관성 관리
- **Compose UI**: Material3, Navigation
- **Architecture Components**: ViewModel, Room, Hilt
- **Kotlin Coroutines**: 비동기 처리

💡 **샘플 프로젝트 참고**: `Week7ComposeTodo/app/build.gradle.kts`

### 2.2 데이터 계층 구현

#### Room Database 구성
- **Entity**: `@Entity` 어노테이션으로 테이블 정의
- **DAO**: 데이터베이스 접근 메서드 정의
- **Database**: Room 데이터베이스 인스턴스
- **Repository**: 데이터 소스 추상화 계층

#### Hilt Module 설정
- Database 인스턴스 싱글톤 제공
- DAO 주입
- Repository 주입

💡 **샘플 프로젝트 참고**: 
- `data/Todo.kt` - Room Entity 정의
- `data/TodoDao.kt` - 데이터베이스 접근 메서드
- `data/TodoRepository.kt` - Repository 패턴
- `di/DatabaseModule.kt` - Hilt 설정

### 2.3 ViewModel과 State 관리

#### UiState 패턴
```kotlin
sealed class UiState<out T> {
    object Loading : UiState<Nothing>()
    object Empty : UiState<Nothing>()
    data class Success<T>(val data: T) : UiState<T>()
    data class Error(val message: String?) : UiState<Nothing>()
}
```

#### ViewModel 핵심 기능
- **Hilt Injection**: `@HiltViewModel`과 `@Inject`
- **StateFlow**: UI 상태 관리
- **Coroutines**: 비동기 데이터베이스 연산
- **Filter 기능**: ALL, ACTIVE, COMPLETED

💡 **샘플 프로젝트 참고**: 
- `ui/state/UiState.kt` - UI 상태 관리
- `viewmodel/TodoViewModel.kt` - ViewModel 구현

### 2.4 Compose UI 구현

#### 주요 UI 컴포넌트

**TodoListScreen**
- UiState로 Loading, Empty, Success, Error 처리
- AnimatedVisibility로 부드러운 UI 전환
- LazyColumn으로 효율적인 목록 렌더링
- TodoFilterBar로 필터링 기능

**TodoDetailScreen**
- 새 Todo 추가 / 기존 Todo 수정
- Priority 선택 (LOW, NORMAL, HIGH)
- 유효성 검사와 저장

**재사용 컴포넌트**
- TodoItem: 개별 Todo 표시
- TodoFilterBar: 필터 선택 바
- EmptyStateView: 빈 상태 표시
- TodoInputField: 입력 필드

💡 **샘플 프로젝트 참고**:
- `ui/screen/TodoListScreen.kt` - 목록 화면
- `ui/screen/TodoDetailScreen.kt` - 상세 화면
- `ui/component/` - 재사용 컴포넌트들

### 2.5 Navigation 설정

#### Navigation Compose 특징
- 타입 안전한 네비게이션
- 중앙 집중식 라우팅 관리
- ViewModel 공유 지원

💡 **샘플 프로젝트 참고**: `navigation/TodoNavigation.kt`

---

## 🔧 3. 과제피드백 (20분)

### 3.1 자주 발생하는 실수와 해결책

#### 실수 1: remember 누락
💡 **샘플 프로젝트 참고**:
- `ui/screen/TodoListScreen.kt` - 목록 화면
- `ui/screen/TodoDetailScreen.kt` - 상세 화면
- `ui/component/` - 재사용 컴포넌트들

### 2.5 Navigation 설정

#### Navigation Compose 특징
- 타입 안전한 네비게이션
- 중앙 집중식 라우팅 관리
- ViewModel 공유 지원

💡 **샘플 프로젝트 참고**: `navigation/TodoNavigation.kt`

---

## 🔧 3. 과제피드백 (20분)

### 3.1 자주 발생하는 실수와 해결책

#### 실수 1: remember 누락
❌ **잘못된 예시**: 리컴포지션마다 초기화
```kotlin
var count = mutableStateOf(0)  // 매번 0으로 초기화
```

✅ **올바른 예시**: 상태 유지
```kotlin
var count by remember { mutableStateOf(0) }
```

#### 실수 2: collectAsState 위치
❌ **잘못된 예시**: Composable 외부에서 collect
```kotlin
fun getTodos(): List<Todo> {
    return viewModel.todos.collectAsState().value  // 컴파일 에러
}
```

✅ **올바른 예시**: Composable 내부에서 collect
```kotlin
@Composable
fun TodoScreen(viewModel: TodoViewModel) {
    val todos by viewModel.todos.collectAsState()
}
```

#### 실수 3: State Hoisting 미적용
❌ **잘못된 예시**: 컴포넌트가 자체 상태 관리
```kotlin
@Composable
fun TodoInput() {
    var text by remember { mutableStateOf("") }  // 외부에서 접근 불가
}
```

✅ **올바른 예시**: State Hoisting
```kotlin
@Composable
fun TodoInput(text: String, onTextChange: (String) -> Unit) {
    TextField(value = text, onValueChange = onTextChange)
}
```

#### 실수 4: Hilt ViewModel 주입 오류
❌ **잘못된 예시**: @HiltViewModel 누락
```kotlin
class TodoViewModel : ViewModel() {  // Hilt가 주입 못함
```

✅ **올바른 예시**: @HiltViewModel 사용
```kotlin
@HiltViewModel
class TodoViewModel @Inject constructor(
    private val repository: TodoRepository
) : ViewModel()
```

### 3.2 성능 최적화 팁

#### LazyColumn key 설정
```kotlin
items(items = todos, key = { it.id }) { todo ->
    TodoItem(todo = todo)
}
```

#### UiState 패턴 활용
```kotlin
when (val state = todosState) {
    is UiState.Loading -> CircularProgressIndicator()
    is UiState.Success -> LazyColumn { /* ... */ }
    is UiState.Error -> ErrorMessage(state.message)
    is UiState.Empty -> EmptyStateView()
}
```

#### AnimatedVisibility 사용
```kotlin
AnimatedVisibility(
    visible = isVisible,
    enter = fadeIn() + expandVertically(),
    exit = fadeOut() + shrinkVertically()
) {
    Content()
}
```

### 3.3 Room + Hilt 통합 팁

#### Database 싱글톤 제공
```kotlin
@InstallIn(SingletonComponent::class)
@Module
object DatabaseModule {
    @Provides
    @Singleton
    fun provideDatabase(@ApplicationContext context: Context): TodoDatabase =
        Room.databaseBuilder(context, TodoDatabase::class.java, "todo_db").build()
}
```

#### Coroutines Flow 활용
```kotlin
@Dao
interface TodoDao {
    @Query("SELECT * FROM todos")
    fun getAllTodos(): Flow<List<Todo>>  // 자동 업데이트
}
```

---

## ❓ 4. Q&A (10분)

### Q1: Compose는 언제 사용해야 하나요?
**A**: 
- **신규 프로젝트**: Compose 표준
- **기존 프로젝트**: 새 화면부터 도입
- **취업 시장**: 필수 기술

### Q2: Room vs 메모리 저장소
**A**:
- **Room**: 영구 저장, SQLite 기반, Flow 지원
- **StateFlow**: 임시 저장, 앱 종료 시 삭제
- **추천**: 중요 데이터는 Room 사용

### Q3: Hilt vs Manual DI
**A**:
- **Hilt**: 자동 주입, 생명주기 관리, 테스트 용이
- **Manual DI**: 간단한 프로젝트, 학습 목적
- **추천**: 실무에서는 Hilt 사용

### Q4: UiState 패턴의 장점
**A**:
- Loading, Success, Error, Empty 상태 관리
- 일관성 있는 UI 처리
- 테스트 용이성

### Q5: Navigation Compose vs Fragment
**A**:
- **Navigation Compose**: 타입 안전, 간단한 API
- **Fragment**: 기존 프로젝트 호환
- **추천**: 새 프로젝트는 Navigation Compose

### Q6: 성능 최적화 팁
**A**:
- LazyColumn key 설정 필수
- remember 올바른 사용
- 불필요한 리컴포지션 방지

### Q7: Preview 활용법
**A**:
- @Preview 어노테이션으로 UI 미리보기
- 다크모드, 다양한 화면 크기 테스트
- 빠른 UI 개발과 테스트

### Q8: 실무 팁
**A**:
- 프로젝트 초반부터 아키텍처 설계
- UiState 패턴 표준화
- 컴포넌트 재사용성 고려

---

## 🎯 핵심 정리

### Modern Android 기술 스택
- **Jetpack Compose**: 선언형 UI 프레임워크
- **Room Database**: SQLite 기반 로컬 데이터베이스
- **Hilt**: 의존성 주입 프레임워크
- **Coroutines + Flow**: 비동기 데이터 처리
- **Navigation Compose**: 타입 안전 네비게이션

### 주요 개념
- **UiState 패턴**: Loading, Success, Error, Empty
- **State Hoisting**: 상태 상위 관리
- **Repository 패턴**: 데이터 소스 추상화
- **ViewModel**: 비즈니스 로직과 UI 분리

### 실무 팁
- LazyColumn key 설정 필수
- AnimatedVisibility로 부드러운 UI
- collectAsState는 Composable 내부에서만
- @HiltViewModel 어노테이션 필수

### 프로젝트 참고
📌 **샘플 프로젝트**: `Week7ComposeTodo/`
- 전체 코드는 프로젝트 파일 참고
- 실행 가능한 예제 코드 포함
- Hilt, Room, Compose 통합 구현

---

**수업 자료 마지막 업데이트: 2025년 9월 21일**