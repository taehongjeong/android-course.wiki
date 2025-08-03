# Android 개발 3주차 강의노트
## 만보기 앱 만들기

**날짜:** 2025년 8월 3일  
**강의 목표:** Android 센서와 백그라운드 서비스를 활용한 만보기 앱 제작

---

## 📱 수업 개요

### 이번 주 학습 내용
- Android 센서 프로그래밍 (가속도계)
- Background Service와 Foreground Service
- App Widget 개발
- SharedPreferences 데이터 저장

### 수업 구성
1. **실무이론 (10분)**: Android 센서 프로그래밍 기초
2. **과제이론 (20분)**: 만보기 앱 구현 방법
3. **과제피드백 (20분)**: 코드 리뷰 및 개선사항
4. **Q&A (10분)**: 질의응답

---

## 1. 실무이론 (10분)

### Android 센서 프로그래밍 기초

#### Sensor API 개요
- **SensorManager**: 센서 관리 시스템 서비스
- **Sensor**: 개별 센서 객체 (가속도계, 자이로스코프 등)
- **SensorEventListener**: 센서 데이터 수신 인터페이스

#### 가속도계 기반 걸음 감지
- **TYPE_ACCELEROMETER**: 3축 가속도 데이터 (x, y, z)
- **걸음 감지 알고리즘**: 가속도 변화량 임계값 방식
- **SENSOR_DELAY_GAME**: 20ms 간격, 적절한 성능과 배터리 균형

```kotlin
// 센서 초기화
sensorManager = getSystemService(SENSOR_SERVICE) as SensorManager
accelerometer = sensorManager.getDefaultSensor(Sensor.TYPE_ACCELEROMETER)

// 센서 리스너 등록
sensorManager.registerListener(
    this, 
    sensor, 
    SensorManager.SENSOR_DELAY_GAME
)
```

#### 걸음 감지 핵심 로직
```kotlin
override fun onSensorChanged(event: SensorEvent?) {
    val x = event.values[0]
    val y = event.values[1] 
    val z = event.values[2]
    
    // 3차원 가속도 크기 계산
    val acceleration = sqrt(x * x + y * y + z * z)
    val deltaAcceleration = acceleration - lastAcceleration
    
    // 임계값 초과 + 시간 간격 체크로 걸음 감지
    if (deltaAcceleration > STEP_THRESHOLD) {
        if (currentTime - lastStepTime > STEP_DELAY_NS) {
            onStepDetected()
        }
    }
}
```

### Foreground Service 개념
- **백그라운드 제한**: Android 8.0+에서 백그라운드 서비스 제한
- **Foreground Service**: 사용자가 인식할 수 있는 백그라운드 작업
- **Notification 필수**: 포그라운드 서비스는 지속적 알림 표시 의무
- **Service Type**: `foregroundServiceType="health"` 명시

---

## 2. 과제이론 (20분)

### App Widget 구현 이론

#### App Widget 구조
- **AppWidgetProvider**: BroadcastReceiver 확장 클래스
- **RemoteViews**: 위젯 UI 원격 조작 객체
- **App Widget Info**: XML로 위젯 설정 정의

#### Widget 설정 파일 (step_counter_widget_info.xml)
```xml
<?xml version="1.0" encoding="utf-8"?>
<appwidget-provider xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:minWidth="110dp"
    android:minHeight="40dp"
    android:updatePeriodMillis="1800000"
    android:initialLayout="@layout/step_counter_widget"
    android:widgetCategory="home_screen"
    tools:targetApi="31" />
```

#### Widget Provider 핵심 메서드
```kotlin
class StepCounterWidgetProvider : AppWidgetProvider() {
    
    override fun onUpdate(context: Context, appWidgetManager: AppWidgetManager, appWidgetIds: IntArray) {
        // 위젯 업데이트 로직
    }
    
    override fun onReceive(context: Context?, intent: Intent?) {
        // 커스텀 브로드캐스트 수신 처리
    }
    
    companion object {
        fun updateAllWidgets(context: Context) {
            // 모든 위젯 강제 업데이트
        }
    }
}
```

### BroadcastReceiver를 활용한 자정 리셋

#### AlarmManager 기반 스케줄링
- **setExactAndAllowWhileIdle**: 정확한 시간에 실행
- **RTC_WAKEUP**: 기기를 깨우고 실행
- **PendingIntent**: 지연 실행 인텐트

#### API 레벨별 권한 처리
```kotlin
when {
    Build.VERSION.SDK_INT >= Build.VERSION_CODES.S -> {
        // API 31+: SCHEDULE_EXACT_ALARM 권한 필요
        if (alarmManager.canScheduleExactAlarms()) {
            alarmManager.setExactAndAllowWhileIdle(...)
        }
    }
    else -> {
        // API 23+: 권한 불필요
        alarmManager.setExactAndAllowWhileIdle(...)
    }
}
```

### 권한 관리 체계

#### 런타임 권한 (API 29+)
```kotlin
// ACTIVITY_RECOGNITION (API 29+)
if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.Q) {
    permissionsToRequest.add(Manifest.permission.ACTIVITY_RECOGNITION)
}

// POST_NOTIFICATIONS (API 33+)
if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU) {
    permissionsToRequest.add(Manifest.permission.POST_NOTIFICATIONS)
}
```

#### 특수 권한 처리
```kotlin
// SCHEDULE_EXACT_ALARM (API 31+)
if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S) {
    if (!alarmManager.canScheduleExactAlarms()) {
        val intent = Intent(Settings.ACTION_REQUEST_SCHEDULE_EXACT_ALARM)
        startActivity(intent)
    }
}
```

### SharedPreferences 데이터 관리

#### JSON 기반 일별 기록
```kotlin
private fun saveDailyStepRecord(date: String, stepCount: Int) {
    val dailyStepsJson = sharedPreferences.getString(KEY_DAILY_STEPS, "{}")
    val dailySteps = JSONObject(dailyStepsJson ?: "{}")
    dailySteps.put(date, stepCount)
    
    sharedPreferences.edit {
        putString(KEY_DAILY_STEPS, dailySteps.toString())
    }
}
```

#### 날짜 기반 자동 초기화
```kotlin
private fun checkAndResetIfNewDay() {
    val today = getTodayDate()
    val lastUpdateDate = sharedPreferences.getString(KEY_LAST_UPDATE_DATE, "")
    
    if (lastUpdateDate != today) {
        // 새로운 날: 걸음 수 초기화 + 어제 기록 저장
        sharedPreferences.edit().apply {
            putInt(KEY_CURRENT_STEPS, 0)
            putString(KEY_LAST_UPDATE_DATE, today)
            apply()
        }
    }
}
```

---

## 3. 과제피드백 (20분)

### 자주 발생하는 구현 오류

#### 1. 센서 권한 관련 오류
**문제**: `ACTIVITY_RECOGNITION` 권한 누락
```kotlin
// ❌ 잘못된 예시
sensorManager.registerListener(this, accelerometer, SensorManager.SENSOR_DELAY_FASTEST)

// ✅ 올바른 예시  
if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.Q) {
    if (ContextCompat.checkSelfPermission(this, Manifest.permission.ACTIVITY_RECOGNITION) 
        != PackageManager.PERMISSION_GRANTED) {
        requestPermissions(arrayOf(Manifest.permission.ACTIVITY_RECOGNITION), REQUEST_CODE)
    }
}
```

**해결책**: API 29+ 에서는 반드시 `ACTIVITY_RECOGNITION` 권한 요청

#### 2. 서비스 상태 관리 오류
**문제**: `getRunningServices()` 사용 (API 26+에서 제한됨)
```kotlin
// ❌ 잘못된 예시
val runningServices = (getSystemService(ACTIVITY_SERVICE) as ActivityManager).getRunningServices(Integer.MAX_VALUE)
val isServiceRunning = runningServices.any { it.service.className == StepCounterService::class.java.name }

// ✅ 올바른 예시
val isServiceRunning = sharedPreferences.getBoolean("service_running", false)
```

**해결책**: SharedPreferences로 서비스 상태 직접 관리

#### 3. 위젯 업데이트 실패
**문제**: 위젯이 실시간으로 업데이트되지 않음
```kotlin
// ❌ 잘못된 예시
appWidgetManager.updateAppWidget(appWidgetId, views)

// ✅ 올바른 예시
// 서비스에서 걸음 감지 시
val widgetIntent = Intent(this, StepCounterWidgetProvider::class.java)
widgetIntent.action = ACTION_UPDATE_WIDGET
sendBroadcast(widgetIntent)

// MainActivity에서 걸음 수 리셋 시
StepCounterWidgetProvider.updateAllWidgets(this)
```

**해결책**: 브로드캐스트를 통한 능동적 위젯 업데이트

#### 4. 센서 정확도 최적화
**문제**: `SENSOR_DELAY_FASTEST` 사용으로 인한 배터리 소모
```kotlin
// ❌ 성능 문제
sensorManager.registerListener(this, accelerometer, SensorManager.SENSOR_DELAY_FASTEST)
// HIGH_SAMPLING_RATE_SENSORS 권한 필요 + 배터리 과소모

// ✅ 최적화된 설정
sensorManager.registerListener(this, accelerometer, SensorManager.SENSOR_DELAY_GAME)
// 20ms 간격, 권한 불필요, 적절한 성능
```

**해결책**: `SENSOR_DELAY_GAME` 사용으로 성능-배터리 균형

### 성능 최적화 포인트

#### 1. 메모리 누수 방지
```kotlin
override fun onDestroy() {
    super.onDestroy()
    sensorManager.unregisterListener(this)  // 센서 리스너 해제
    stopPeriodicUpdate()  // 핸들러 콜백 제거
}
```

#### 2. 불필요한 UI 업데이트 최소화
```kotlin
private fun startPeriodicUpdate() {
    updateRunnable = object : Runnable {
        override fun run() {
            updateStepDisplay()
            handler.postDelayed(this, 1000) // 1초 간격으로 제한
        }
    }
}
```

#### 3. API 호환성 코드 패턴
```kotlin
// API 레벨별 분기 처리 표준 패턴
when {
    Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU -> {
        // API 33+ 로직
    }
    Build.VERSION.SDK_INT >= Build.VERSION_CODES.S -> {
        // API 31+ 로직  
    }
    Build.VERSION.SDK_INT >= Build.VERSION_CODES.Q -> {
        // API 29+ 로직
    }
    else -> {
        // 이전 버전 로직
    }
}
```

### 디버깅 팁

#### 1. 센서 데이터 로깅
```kotlin
override fun onSensorChanged(event: SensorEvent?) {
    val acceleration = sqrt(x * x + y * y + z * z)
    Log.d("StepCounter", "Acceleration: $acceleration, Delta: $deltaAcceleration")
    
    if (deltaAcceleration > STEP_THRESHOLD) {
        Log.d("StepCounter", "Step detected! Count: $stepCount")
    }
}
```

#### 2. 위젯 상태 확인
```kotlin
private fun updateWidgets() {
    try {
        val stepCount = sharedPreferences.getInt(KEY_CURRENT_STEPS, 0)
        Log.d("Widget", "Updating widget with step count: $stepCount")
    } catch (e: Exception) {
        Log.e("Widget", "Widget update failed: ${e.message}")
    }
}
```

---

## 4. Q&A (10분)

### 자주 묻는 질문들

#### Q1: 걸음 감지 정확도를 높이려면?
**A**: 
- 임계값 조정: `STEP_THRESHOLD = 11.0f` → 개인별 보정 가능
- 시간 간격 조정: `STEP_DELAY_NS = 250_000_000L` → 더 정확한 걸음 주기
- 필터링 추가: 이동평균 등으로 노이즈 제거

#### Q2: 위젯이 업데이트되지 않는 이유?
**A**:
- 위젯 업데이트 주기: 30분 제한 → 브로드캐스트로 즉시 업데이트
- 앱이 강제종료된 경우: 서비스가 중지되어 업데이트 안됨
- 배터리 최적화: 백그라운드 앱 제한으로 서비스 중지 가능

#### Q3: 왜 `SENSOR_DELAY_FASTEST` 대신 `SENSOR_DELAY_GAME`을 사용하나?
**A**:
- `SENSOR_DELAY_FASTEST`: `HIGH_SAMPLING_RATE_SENSORS` 권한 필요
- 배터리 소모 심각: 200Hz vs 50Hz 차이
- 걸음 감지에는 20ms 간격도 충분히 정확함

#### Q4: 자정 리셋이 작동하지 않는다면?
**A**:
- `SCHEDULE_EXACT_ALARM` 권한 확인 (API 31+)
- 배터리 최적화 해제 설정 안내
- 부팅 완료 시 알람 재설정: `BOOT_COMPLETED` 리시버

#### Q5: 서비스가 시스템에 의해 종료되는 문제?
**A**:
- `START_STICKY` 반환: 시스템이 서비스 재시작
- Foreground Service: 우선순위 높은 서비스로 분류
- 배터리 최적화 예외: 사용자에게 설정 안내

#### Q6: SharedPreferences vs Room Database 선택 기준?
**A**:
- **SharedPreferences**: 간단한 설정값, 소량 데이터
- **Room**: 복잡한 쿼리, 대량 데이터, 관계형 데이터
- 본 프로젝트: 일일 걸음 수 정도는 SharedPreferences 적합

#### Q7: 센서 정확도 개선 방법?
**A**:
- **걸음 패턴 학습**: 사용자별 보정 알고리즘
- **다중 센서 융합**: 가속도계 + 자이로스코프
- **머신러닝 적용**: TensorFlow Lite로 걸음 패턴 분류

#### Q8: 실제 배포 시 고려사항?
**A**:
- **권한 설명**: 사용자에게 권한 필요성 명확히 안내
- **배터리 최적화**: 사용법 가이드 제공
- **기기 호환성**: 센서 없는 기기 대응 방안
- **프라이버시**: 걸음 데이터 처리 정책 명시

### 추천 개선 방향
1. **UI/UX 개선**: 걸음 수 그래프, 주간/월간 통계
2. **목표 설정**: 사용자 맞춤형 목표 설정 기능  
3. **사회적 기능**: 친구와 걸음 수 비교, 챌린지
4. **건강 연동**: Google Fit, Samsung Health 연동
5. **알림 기능**: 목표 달성, 활동 부족 시 알림

---

### 핵심 학습 포인트 요약

1. **Sensor API**: 가속도계 기반 걸음 감지 알고리즘
2. **Foreground Service**: 백그라운드 센서 모니터링
3. **App Widget**: RemoteViews를 통한 홈스크린 위젯
4. **BroadcastReceiver**: AlarmManager를 활용한 스케줄링
5. **권한 관리**: API 레벨별 런타임 권한 처리
6. **데이터 관리**: SharedPreferences + JSON 방식
7. **성능 최적화**: 센서 딜레이, 업데이트 주기 최적화

**다음 주 예고**: 네트워크 통신과 RESTful API 연동 (Retrofit + RecyclerView)