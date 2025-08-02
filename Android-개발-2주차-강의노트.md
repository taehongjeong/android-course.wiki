# Android 개발 2주차 강의노트
## 포모도로 타이머 앱 만들기

**날짜:** 2025년 7월 27일  
**강의 목표:** Activity 생명주기를 이해하고 시간 기반 기능을 가진 포모도로 타이머 앱 제작

---

## 📱 수업 개요

- Activity 생명주기 학습 (1주차 Fragment 생명주기와 비교)
- CountDownTimer를 활용한 포모도로 타이머 앱 제작
- 25분 작업 / 5분 휴식 타이머
- 시작/일시정지/건너뛰기 기능
- 기본 알림음과 Notification 구현
- SharedPreferences로 상태 저장

### 학습 목표
- Activity 생명주기 이해 (onCreate, onResume, onPause, onDestroy)
- CountDownTimer 사용법 습득
- Notification Channel 생성 및 알림 표시
- RingtoneManager로 기본 알림음 재생
- SharedPreferences로 타이머 상태 저장/복원
- Material Design FAB(Floating Action Button) 활용

---

## 📂 1. 프로젝트 구조

실제 Week2MyPomodoroTimer 프로젝트 구조:

```
Week2MyPomodoroTimer/
├── app/
│   ├── src/main/
│   │   ├── java/com/example/mypomodorotimer/
│   │   │   ├── MainActivity.kt          ← 메인 액티비티
│   │   │   ├── TimerState.kt           ← 타이머 상태 enum
│   │   │   └── NotificationHelper.kt    ← 알림 헬퍼
│   │   └── res/
│   │       ├── layout/
│   │       │   └── activity_main.xml    ← 메인 레이아웃
│   │       ├── drawable/
│   │       │   └── circular_progress.xml ← 원형 프로그레스
│   │       └── values/
│   │           └── colors.xml           ← 색상 정의
│   └── build.gradle.kts
└── build.gradle.kts
```

### 주요 구성 요소
- **MainActivity**: 타이머 로직 및 UI 관리
- **TimerState**: 타이머 상태 관리 (STOPPED, RUNNING, PAUSED)
- **NotificationHelper**: 알림 생성 및 표시
- **circular_progress.xml**: 원형 프로그레스바 drawable
- **기본 시스템 아이콘 사용**: android.R.drawable.ic_media_play/pause

---

## 🔄 1주차 내용 복습

### Fragment vs Activity 생명주기 비교

#### Fragment (1주차)
```kotlin
// Fragment는 View 생명주기가 별도로 존재
override fun onCreateView(...): View  // View 생성
override fun onViewCreated(...)       // View 초기화
override fun onDestroyView()          // View 정리
```

#### Activity (2주차)
```kotlin
// Activity는 View와 생명주기가 통합
override fun onCreate(...)  // View 생성 + 초기화
override fun onDestroy()   // 모든 리소스 정리
```

#### 주요 차이점
- **복잡도**: Fragment는 더 복잡, Activity는 단순
- **재사용성**: Fragment는 여러 Activity에서 재사용 가능
- **백스택**: Fragment는 자체 백스택 관리 가능
- **이번 주 선택 이유**: 타이머는 단일 화면으로 충분 → Activity 사용

---

## 🎨 2. 실무이론 (10분)

### 2.1 Activity 생명주기

```kotlin
class MainActivity : AppCompatActivity() {
    // onCreate: Activity 생성 시 1번만 호출
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        // View 초기화, 리스너 설정
    }
    
    // onResume: 사용자와 상호작용 가능
    override fun onResume() {
        super.onResume()
        // 타이머 상태 복원, UI 업데이트
    }
    
    // onPause: 다른 Activity가 포커스 받음
    override fun onPause() {
        super.onPause()
        // 타이머 상태 저장, 알림 표시
    }
    
    // onDestroy: Activity 종료
    override fun onDestroy() {
        super.onDestroy()
        // 리소스 정리 (타이머, MediaPlayer)
    }
}
```

### 2.2 타이머 상태 관리 - TimerState.kt

```kotlin
package com.example.mypomodorotimer

enum class TimerState {
    STOPPED,   // 타이머 정지 상태
    RUNNING,   // 타이머 실행 중
    PAUSED     // 타이머 일시정지
}
```

### 2.3 CountDownTimer 기본 사용법

```kotlin
// CountDownTimer 생성 및 시작
private lateinit var timer: CountDownTimer

timer = object : CountDownTimer(millisInFuture, countDownInterval) {
    override fun onTick(millisUntilFinished: Long) {
        // 매 초마다 호출 (UI 업데이트)
        val secondsRemaining = millisUntilFinished / 1000
        updateUI(secondsRemaining)
    }
    
    override fun onFinish() {
        // 타이머 완료 시 호출
        playSound()
        showNotification()
    }
}.start()

// 타이머 취소
timer.cancel()
```

### 2.4 Notification 기본 구조

```kotlin
// 1. Channel 생성 (Min SDK 28이므로 버전 체크 불필요)
val channel = NotificationChannel(
    CHANNEL_ID,
    "포모도로 타이머",
    NotificationManager.IMPORTANCE_HIGH
)
notificationManager.createNotificationChannel(channel)

// 2. Notification 생성 및 표시
val notification = NotificationCompat.Builder(context, CHANNEL_ID)
    .setSmallIcon(android.R.drawable.ic_dialog_info)
    .setContentTitle("포모도로 완료!")
    .setContentText("휴식 시간입니다")
    .setPriority(NotificationCompat.PRIORITY_HIGH)
    .build()

notificationManager.notify(NOTIFICATION_ID, notification)
```

---

## 📝 3. 과제이론 (20분)

### 3.1 MainActivity 구현
    
```kotlin
package com.example.mypomodorotimer

class MainActivity : AppCompatActivity() {
    private lateinit var binding: ActivityMainBinding
    private lateinit var notificationHelper: NotificationHelper
    
    // 타이머 관련 변수
    // nullable로 선언하여 안전한 처리 가능 (lateinit보다 안전)
    private var timer: CountDownTimer? = null
    private var timerState = TimerState.STOPPED
    private var timerLengthSeconds = 0L
    private var secondsRemaining = 0L
    
    // 포모도로 관련 변수
    private var pomodoroCount = 0
    private var isWorkTime = true
    
    // 알림 권한 요청을 위한 런처
    private val requestPermissionLauncher = registerForActivityResult(
        ActivityResultContracts.RequestPermission()
    ) { isGranted ->
        if (isGranted) {
            Toast.makeText(this, getString(R.string.notification_permission_granted), Toast.LENGTH_SHORT).show()
        }
    }
    
    companion object {
        // 테스트 시 1L로 변경 가능, 실제 사용 시 25L
        private const val WORK_TIME_MINUTES = 25L
        private const val BREAK_TIME_MINUTES = 5L
        // 4번째 포모도로 후 긴 휴식
        private const val LONG_BREAK_TIME_MINUTES = 15L
        private const val PREFS_NAME = "PomodoroPrefs"
        private const val KEY_TIMER_STATE = "timerState"
        private const val KEY_SECONDS_REMAINING = "secondsRemaining"
        private const val KEY_TIMER_LENGTH = "timerLength"
        private const val KEY_IS_WORK_TIME = "isWorkTime"
        private const val KEY_POMODORO_COUNT = "pomodoroCount"
    }
    
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        // Activity 생명주기: 처음 생성될 때 1번만 호출
        binding = ActivityMainBinding.inflate(layoutInflater)
        setContentView(binding.root)
        
        // 초기화
        createNotificationChannel()
        notificationHelper = NotificationHelper(this)
        setupClickListeners()
        restoreTimerState()
    }
    
    private fun setupClickListeners() {
        // Play/Pause 버튼
        binding.fabPlayPause.setOnClickListener {
            when (timerState) {
                TimerState.STOPPED -> {
                    startTimer()
                    timerState = TimerState.RUNNING
                }
                TimerState.RUNNING -> {
                    timer.cancel()
                    timerState = TimerState.PAUSED
                }
                TimerState.PAUSED -> {
                    startTimer()
                    timerState = TimerState.RUNNING
                }
            }
            updateButtons()
        }
        
        // 중지 버튼 (다이얼로그 표시)
        binding.fabStop.setOnClickListener {
            MaterialAlertDialogBuilder(this)
                .setTitle("타이머 중지")
                .setMessage("타이머를 중지하시겠습니까?")
                .setPositiveButton("예") { _, _ ->
                    timer.cancel()
                    onTimerFinished(true)
                }
                .setNegativeButton("아니오", null)
                .show()
        }
    }
}
```

### 3.2 타이머 핵심 로직 구현

```kotlin
private fun startTimer() {
    // CountDownTimer: Android 기본 제공 카운트다운 클래스
    // millisInFuture: 전체 시간 (밀리초)
    // countDownInterval: 업데이트 간격 (보통 1000ms = 1초)
    timer = object : CountDownTimer(secondsRemaining * 1000, 1000) {
        override fun onTick(millisUntilFinished: Long) {
            // 매 간격마다 호출되어 UI 업데이트
            secondsRemaining = millisUntilFinished / 1000
            updateCountdownUI()
        }
        
        override fun onFinish() {
            // 타이머 완료 시 호출
            onTimerFinished(false)
        }
    }.start()
}

private fun onTimerFinished(isCancelled: Boolean) {
    if (!isCancelled) {
        // 알림음 재생 (기본 알림음 사용)
        playSound()
        
        // 진동 재생
        vibrate()
        
        // 작업 완료 시 포모도로 카운트 증가
        if (isWorkTime) {
            pomodoroCount++
            binding.textPomodoroCount.text = getString(R.string.pomodoro_count_format, pomodoroCount)
        }
        
        // 알림 표시
        val message = if (isWorkTime) {
            getString(R.string.work_complete_message)
        } else {
            getString(R.string.break_complete_message)
        }
        notificationHelper.showTimerFinishedNotification(message)
        
        // 다음 세션 준비
        switchToNextSession()
    } else {
        // 타이머 중지
        timerState = TimerState.STOPPED
        secondsRemaining = 0
        updateCountdownUI()
        updateButtons()
    }
}

private fun switchToNextSession() {
    // 작업/휴식 전환
    isWorkTime = !isWorkTime
    
    // 타이머 길이 설정
    timerLengthSeconds = if (isWorkTime) {
        WORK_TIME_MINUTES * 60
    } else {
        // 4번째 포모도로 후에는 긴 휴식
        if (pomodoroCount % 4 == 0 && pomodoroCount > 0) {
            LONG_BREAK_TIME_MINUTES * 60
        } else {
            BREAK_TIME_MINUTES * 60
        }
    }
    
    secondsRemaining = timerLengthSeconds
    timerState = TimerState.STOPPED
    
    updateUI()
    updateButtons()
}
```

### 3.3 기본 알림음 재생

```kotlin
private fun playSound() {
    try {
        // 시스템 기본 알림음 사용
        val notification = RingtoneManager.getDefaultUri(RingtoneManager.TYPE_NOTIFICATION)
        val ringtone = RingtoneManager.getRingtone(applicationContext, notification)
        ringtone.play()
    } catch (_: Exception) {
        // 사운드 재생 실패 시 무시
        Toast.makeText(this, getString(R.string.sound_play_error), Toast.LENGTH_SHORT).show()
    }
}

// 진동 기능 (권한 체크 필수)
private fun vibrate() {
    // 진동 권한 체크
    if (ContextCompat.checkSelfPermission(this, Manifest.permission.VIBRATE) 
        == PackageManager.PERMISSION_GRANTED) {
        try {
            val vibrator = if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S) {
                // Android S(31) 이상에서는 VibratorManager 사용
                val vibratorManager = getSystemService(VIBRATOR_MANAGER_SERVICE) as android.os.VibratorManager
                vibratorManager.defaultVibrator
            } else {
                // 이전 버전에서는 deprecated API 사용
                @Suppress("DEPRECATION")
                getSystemService(VIBRATOR_SERVICE) as Vibrator
            }
            vibrator.vibrate(VibrationEffect.createOneShot(1000, VibrationEffect.DEFAULT_AMPLITUDE))
        } catch (e: SecurityException) {
            // 진동 권한이 없는 경우 무시
            e.printStackTrace()
        }
    }
}
```

### 3.4 NotificationHelper 구현

```kotlin
package com.example.mypomodorotimer

import java.util.Locale

/**
 * 알림 관련 기능을 처리하는 헬퍼 클래스
 * 타이머 완료 알림, 백그라운드 실행 알림 등을 관리
 */
class NotificationHelper(private val context: Context) {
    companion object {
        const val CHANNEL_ID = "pomodoro_timer_channel"
        private const val TIMER_RUNNING_ID = 1001
        private const val TIMER_FINISHED_ID = 1002
    }
    
    fun showTimerFinishedNotification(message: String) {
        val intent = Intent(context, MainActivity::class.java)
        val pendingIntent = PendingIntent.getActivity(
            context, 0, intent,
            PendingIntent.FLAG_UPDATE_CURRENT or PendingIntent.FLAG_IMMUTABLE
        )
        
        val notification = NotificationCompat.Builder(context, CHANNEL_ID)
            .setSmallIcon(android.R.drawable.ic_dialog_info)
            .setContentTitle("포모도로 타이머")
            .setContentText(message)
            .setPriority(NotificationCompat.PRIORITY_HIGH)
            .setContentIntent(pendingIntent)
            .setAutoCancel(true)
            .build()
        
        // 알림 권한 체크 (Android 13+)
        if (Build.VERSION.SDK_INT < Build.VERSION_CODES.TIRAMISU ||
            ContextCompat.checkSelfPermission(context, Manifest.permission.POST_NOTIFICATIONS) 
            == PackageManager.PERMISSION_GRANTED) {
            try {
                NotificationManagerCompat.from(context).notify(NOTIFICATION_ID, notification)
            } catch (e: SecurityException) {
                e.printStackTrace()
            }
        }
    }
    
    fun showTimerRunningNotification(secondsRemaining: Long, status: String) {
        val minutes = secondsRemaining / 60
        val seconds = secondsRemaining % 60
        val timeText = String.format("%02d:%02d", minutes, seconds)
        
        val notification = NotificationCompat.Builder(context, CHANNEL_ID)
            .setSmallIcon(android.R.drawable.ic_menu_recent_history)
            .setContentTitle(status)
            .setContentText("남은 시간: $timeText")
            .setPriority(NotificationCompat.PRIORITY_LOW)
            .setOngoing(true)
            .build()
        
        // 알림 권한 체크 (Android 13+)
        if (Build.VERSION.SDK_INT < Build.VERSION_CODES.TIRAMISU ||
            ContextCompat.checkSelfPermission(context, Manifest.permission.POST_NOTIFICATIONS) 
            == PackageManager.PERMISSION_GRANTED) {
            try {
                NotificationManagerCompat.from(context).notify(NOTIFICATION_ID, notification)
            } catch (e: SecurityException) {
                e.printStackTrace()
            }
        }
    }
}
```

---

## 📋 4. UI 레이아웃

### 4.1 activity_main.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:background="@color/work_background">
    
    <!-- 세션 타입 표시 -->
    <TextView
        android:id="@+id/textSessionType"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="작업 시간"
        android:textSize="28sp"
        android:textStyle="bold"
        android:layout_marginTop="32dp"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent" />
    
    <!-- 포모도로 카운트 -->
    <TextView
        android:id="@+id/textPomodoroCount"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="완료한 포모도로: 0"
        android:textSize="16sp"
        android:layout_marginTop="8dp"
        app:layout_constraintTop_toBottomOf="@id/textSessionType"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent" />
    
    <!-- 타이머 영역 -->
    <FrameLayout
        android:layout_width="280dp"
        android:layout_height="280dp"
        app:layout_constraintTop_toBottomOf="@id/textPomodoroCount"
        app:layout_constraintBottom_toTopOf="@id/layoutButtons"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent">
        
        <!-- 원형 프로그레스바 -->
        <ProgressBar
            android:id="@+id/progressCountdown"
            style="?android:attr/progressBarStyleHorizontal"
            android:layout_width="match_parent"
            android:layout_height="match_parent"
            android:max="100"
            android:progress="0"
            android:progressDrawable="@drawable/circular_progress" />
        
        <!-- 시간 표시 -->
        <TextView
            android:id="@+id/textCountdown"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_gravity="center"
            android:text="25:00"
            android:textSize="48sp"
            android:textStyle="bold"
            android:textColor="@color/black" />
    </FrameLayout>
    
    <!-- 버튼 그룹 -->
    <LinearLayout
        android:id="@+id/layoutButtons"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:orientation="horizontal"
        android:layout_marginBottom="48dp"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent">
        
        <!-- 중지 버튼 -->
        <com.google.android.material.floatingactionbutton.FloatingActionButton
            android:id="@+id/fabStop"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_margin="8dp"
            app:fabSize="mini"
            android:enabled="false"
            app:srcCompat="@android:drawable/ic_menu_close_clear_cancel" />
        
        <!-- 재생/일시정지 버튼 -->
        <com.google.android.material.floatingactionbutton.FloatingActionButton
            android:id="@+id/fabPlayPause"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_margin="8dp"
            app:srcCompat="@android:drawable/ic_media_play" />
        
        <!-- 건너뛰기 버튼 -->
        <com.google.android.material.floatingactionbutton.FloatingActionButton
            android:id="@+id/fabSkip"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_margin="8dp"
            app:fabSize="mini"
            android:visibility="gone"
            app:srcCompat="@android:drawable/ic_media_next" />
    </LinearLayout>
    
</androidx.constraintlayout.widget.ConstraintLayout>
```

### 4.2 circular_progress.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<layer-list xmlns:android="http://schemas.android.com/apk/res/android">
    <!-- 배경 원 -->
    <item>
        <shape
            android:shape="ring"
            android:thickness="8dp"
            android:useLevel="false">
            <solid android:color="@color/progress_background" />
        </shape>
    </item>
    
    <!-- 진행률 표시 원 -->
    <item>
        <rotate
            android:fromDegrees="270"
            android:toDegrees="270">
            <shape
                android:shape="ring"
                android:thickness="8dp"
                android:useLevel="true">
                <solid android:color="@color/work_progress" />
            </shape>
        </rotate>
    </item>
</layer-list>
```

### 4.3 colors.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <!-- 기본 색상 -->
    <color name="purple_200">#FFBB86FC</color>
    <color name="purple_500">#FF6200EE</color>
    <color name="purple_700">#FF3700B3</color>
    <color name="teal_200">#FF03DAC5</color>
    <color name="teal_700">#FF018786</color>
    <color name="black">#FF000000</color>
    <color name="white">#FFFFFFFF</color>
    
    <!-- 포모도로 색상 -->
    <color name="work_background">#FFEBEB</color>
    <color name="break_background">#E8F5E9</color>
    <color name="progress_background">#E0E0E0</color>
    <color name="work_progress">#F44336</color>
    <color name="break_progress">#4CAF50</color>
</resources>
```

---

## 🔧 5. 과제피드백 (20분)

### 5.1 AndroidManifest.xml 필수 설정

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    
    <!-- 필수 권한 -->
    <uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
    <uses-permission android:name="android.permission.VIBRATE" />
    
    <application
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:theme="@style/Theme.MyPomodoroTimer">
        
        <activity
            android:name=".MainActivity"
            android:exported="true"
            android:configChanges="orientation|screenSize">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>
</manifest>
```

### 5.2 자주 발생하는 오류와 해결법

#### 권한 문제 (Android 13+)
```kotlin
// 문제: 알림이 표시되지 않음
// 해결: POST_NOTIFICATIONS 권한 요청
private val requestPermissionLauncher = registerForActivityResult(
    ActivityResultContracts.RequestPermission()
) { isGranted ->
    if (isGranted) {
        Toast.makeText(this, "알림 권한이 허용되었습니다", Toast.LENGTH_SHORT).show()
    }
}

// onCreate에서 권한 확인
if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU) {
    if (ContextCompat.checkSelfPermission(
        this, Manifest.permission.POST_NOTIFICATIONS
    ) != PackageManager.PERMISSION_GRANTED) {
        requestPermissionLauncher.launch(Manifest.permission.POST_NOTIFICATIONS)
    }
}
```

#### 백그라운드 상태 복원 문제
```kotlin
// 문제: 앱 재시작 시 타이머가 초기화됨
// 해결: SharedPreferences에 상태 저장/복원
private fun saveTimerState() {
    val prefs = getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE)
    prefs.edit().apply {
        putInt("timerState", timerState.ordinal)
        putLong("secondsRemaining", secondsRemaining)
        putBoolean("isWorkTime", isWorkTime)
        putInt("pomodoroCount", pomodoroCount)
        apply()
    }
}

private fun restoreTimerState() {
    val prefs = getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE)
    timerState = TimerState.values()[prefs.getInt("timerState", 0)]
    secondsRemaining = prefs.getLong("secondsRemaining", WORK_TIME_MINUTES * 60)
    isWorkTime = prefs.getBoolean("isWorkTime", true)
    pomodoroCount = prefs.getInt("pomodoroCount", 0)
    
    // UI 업데이트
    updateUI()
    
    // 실행 중이었다면 타이머 재시작
    if (timerState == TimerState.RUNNING) {
        startTimer()
    }
}
```

### 5.2 UI 업데이트 관련 문제

#### 프로그레스바 업데이트
```kotlin
// 문제: 프로그레스바가 업데이트되지 않음
// 해결: 올바른 계산식 사용
private fun updateCountdownUI() {
    // 시간 텍스트 업데이트
    val minutesRemaining = secondsRemaining / 60
    val secondsInMinuteRemaining = secondsRemaining % 60
    val secondsStr = secondsInMinuteRemaining.toString()
    binding.textCountdown.text = "$minutesRemaining:${if (secondsStr.length == 2) secondsStr else "0$secondsStr"}"
    
    // 프로그레스 계산 (0~100)
    val progress = if (timerLengthSeconds > 0) {
        ((timerLengthSeconds - secondsRemaining).toFloat() / timerLengthSeconds * 100).toInt()
    } else {
        0
    }
    binding.progressCountdown.progress = progress
}
```

#### 버튼 상태 관리
```kotlin
// 문제: 버튼 아이콘이 제대로 변경되지 않음
// 해결: 명확한 상태 관리
private fun updateButtons() {
    when (timerState) {
        TimerState.RUNNING -> {
            binding.fabPlayPause.setImageResource(android.R.drawable.ic_media_pause)
            binding.fabStop.isEnabled = true
            binding.fabSkip.visibility = View.VISIBLE
        }
        TimerState.STOPPED -> {
            binding.fabPlayPause.setImageResource(android.R.drawable.ic_media_play)
            binding.fabStop.isEnabled = false
            binding.fabSkip.visibility = View.GONE
        }
        TimerState.PAUSED -> {
            binding.fabPlayPause.setImageResource(android.R.drawable.ic_media_play)
            binding.fabStop.isEnabled = true
            binding.fabSkip.visibility = View.VISIBLE
        }
    }
}
```

### 5.3 메모리 누수 방지

```kotlin
// 문제: 타이머나 MediaPlayer가 정리되지 않음
// 해결: onDestroy에서 리소스 정리
override fun onDestroy() {
    super.onDestroy()
    countDownTimer?.cancel()  // 타이머 취소
    mediaPlayer?.release()    // MediaPlayer 해제
}
```

---

## ❓ 6. Q&A (10분)

### Q1: CountDownTimer vs Handler, 어떤 것을 사용해야 하나요?
- **CountDownTimer**: 간단한 카운트다운에 적합, 구현이 쉬움
- **Handler + Runnable**: 더 정밀한 제어 필요 시, 복잡한 타이머 로직
- **CoroutineScope + delay**: 현대적 접근, 코루틴 사용 시

### Q2: 백그라운드에서도 정확히 동작하게 하려면?
- **Foreground Service**: 가장 확실한 방법
- **WorkManager**: 정확한 시간이 중요하지 않은 경우
- **AlarmManager**: 특정 시간에 작업 예약

### Q3: 긴 휴식 기능을 추가하려면?
```kotlin
// 4번째 포모도로마다 긴 휴식
if (pomodoroCount % 4 == 0 && pomodoroCount > 0) {
    LONG_BREAK_TIME_MINUTES * 60  // 15분
} else {
    BREAK_TIME_MINUTES * 60       // 5분
}
```

### Q4: 사용자가 타이머 시간을 설정하게 하려면?
- NumberPicker 사용
- EditText + 유효성 검사
- Slider/SeekBar 활용
- Material TimePicker (시간 선택용)

### Q5: 알림이 Android 13에서 안 나타나요
- POST_NOTIFICATIONS 권한 필요
- 앱 설정에서 알림 권한 확인
- NotificationChannel 중요도 HIGH로 설정

---

## 🐛 디버깅 팁

### Logcat 활용
- "PomodoroTimer" 태그로 필터링
- 타이머 상태 변경 시 로그 출력
- SharedPreferences 값 확인

### 자주 발생하는 문제와 해결법

**1. 백그라운드에서 타이머가 멈추는 문제**
- 기본 동작임 (배터리 최적화)
- 해결: Foreground Service 구현 필요
- 현재는 알림으로 상태 표시만 제공

**2. 알림이 표시되지 않는 문제**
- AndroidManifest.xml 권한 확인
- 설정 → 앱 → 알림 권한 확인
- Android 13 이상: 명시적 권한 요청 필수

**3. 화면 회전 시 타이머 리셋**
- AndroidManifest.xml에 configChanges 추가:
```xml
android:configChanges="orientation|screenSize|keyboardHidden"
```

**4. circular_progress.xml 파일 누락**
- res/drawable 폴더에 추가 필수
- 섹션 4.2 참고

### 성능 최적화 팁

1. **메모리 누수 방지**
   - onDestroy()에서 timer?.cancel() 필수
   - 리스너 해제 확인

2. **배터리 최적화**
   - 불필요한 UI 업데이트 최소화
   - 백그라운드 작업 최적화

3. **코드 최적화**
   - nullable 타입 활용 (lateinit 대신)
   - 안전 호출 연산자(?.) 사용

---

## 💡 고급 기능 아이디어

### 긴 휴식 타이머 (4 포모도로마다 15분)
- pomodoroCount % 4 == 0 체크
- 별도의 LONG_BREAK_TIME 상수 정의
- UI에 "긴 휴식 시간" 표시

### 시간 커스터마이징
- Settings Activity 추가
- SharedPreferences에 사용자 설정 저장
- NumberPicker 또는 SeekBar 사용

### 통계 기능
- 일별/주별/월별 포모도로 횟수
- Room Database 사용
- MPAndroidChart 라이브러리로 시각화

### Foreground Service
- 백그라운드에서도 정확한 타이머
- 상태바에 지속적인 알림
- Service + Notification 결합

---

## 📋 주요 구현 체크리스트

### 필수 구현 사항
- [ ] Activity 생명주기 메서드 구현
- [ ] CountDownTimer로 25분/5분 타이머
- [ ] 시작/일시정지/중지/건너뛰기 기능
- [ ] 기본 알림음 재생 (RingtoneManager)
- [ ] Notification 표시
- [ ] SharedPreferences 상태 저장/복원
- [ ] 포모도로 카운트 표시
- [ ] 작업/휴식 UI 색상 변경

### 선택 구현 사항
- [ ] 긴 휴식 시간 (4 포모도로마다)
- [ ] 진동 기능
- [ ] 백그라운드 알림
- [ ] 다크 모드 지원

---

*수업 자료 마지막 업데이트: 2025년 7월 27일*
---

## 🔄 최신 변경사항

### 코드 업데이트 (2025년 7월 27일)
1. **nullable 타이머 변수**: `lateinit var timer` 대신 `private var timer: CountDownTimer? = null` 사용
2. **알림 권한 런처**: Android 13+ 알림 권한 요청을 위한 `ActivityResultContracts` 사용
3. **긴 휴식 기능**: 4번째 포모도로 후 15분 긴 휴식 추가
4. **VibratorManager**: Android S(31) 이상에서 deprecated VIBRATOR_SERVICE 대신 VibratorManager 사용
5. **문자열 리소스**: 하드코딩된 문자열 대신 strings.xml 리소스 사용
6. **알림 ID 분리**: 실행 중/완료 알림을 별도 ID로 관리
7. **프로그레스 바 Overdraw 제거**: XML에서 배경색 제거, 코드에서 동적 설정

### lint 경고 수정
- SetTextI18n 경고 해결: `getString(R.string.timer_format)` 사용
- UnusedResources 경고 해결: timer_format 문자열 활용
- Overdraw 경고 해결: 레이아웃 배경색 제거
- Deprecated API 경고 해결: VibratorManager 사용

---

*수업 자료 마지막 업데이트: 2025년 7월 27일*
