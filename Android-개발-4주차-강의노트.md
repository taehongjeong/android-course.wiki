# Android 개발 4주차 강의노트
## 날씨 앱 만들기 - API 보안 관리와 MVVM 패턴

**날짜:** 2025년 8월 10일  
**강의 목표:** API 보안 관리, Room Database, Retrofit을 활용한 날씨 앱 구현

---

## 📱 수업 개요

### 이번 주 학습 내용
- **API 키 보안 관리**: local.properties + BuildConfig 패턴
- **두 개의 Weather API**: KMA 기상청 + OpenWeather API 연동
- **MVVM 아키텍처**: Repository 패턴 구현
- **Room Database**: 오프라인 데이터 저장
- **Retrofit + Coroutines**: 비동기 네트워크 통신

### 수업 구성
1. **실무이론 (10분)**: Room Database와 Retrofit 기초
2. **과제이론 (20분)**: 날씨 앱 구현 상세 방법
3. **과제피드백 (20분)**: 흔한 실수와 해결책
4. **Q&A (10분)**: 질의응답

---

## 1. 실무이론 (10분)

### API 키 보안 관리 핵심

#### 문제점: API 키 하드코딩
- 소스 코드에 API 키 직접 작성 → 보안 위험
- Git 저장소에 API 키 노출
- 앱 디컴파일 시 API 키 추출 가능

#### 해결책: local.properties + BuildConfig
```kotlin
// 1. local.properties (Git 제외)
OPEN_WEATHER_API_KEY=your_actual_api_key
KMA_WEATHER_API_KEY=your_actual_kma_key

// 2. build.gradle.kts
buildConfigField("String", "API_KEY", 
    "\"${localProperties.getProperty("OPEN_WEATHER_API_KEY")}\"")

// 3. 코드에서 사용
val apiKey = BuildConfig.API_KEY
```

### Weather API 연동 개념

#### KMA 기상청 API vs OpenWeather API
- **KMA**: 한국 특화, 격자 좌표 시스템, 한글 날씨 정보
- **OpenWeather**: 전 세계 지원, 도시명 기반, 영어 기본

```kotlin
// API 모드 전환 구조
enum class ApiMode {
    KMA_WEATHER,
    OPEN_WEATHER
}
```

---

## 2. 과제이론 (20분)

### API 키 보안 관리 구현

**1단계: local.properties 생성**
```properties
# local.properties (Git에서 제외됨)
sdk.dir=/your/android/sdk/path

# API Keys (DO NOT COMMIT)
OPEN_WEATHER_API_KEY=89cc26cae4fe23afe104f26d4d696f4f
KMA_WEATHER_API_KEY=/2KoDqwDDK8EJLhkLVeB4Ke2LBP4iFa8Fj8A7OBlfIiJdB+U8B2PIiw0KT/61+BbksYToof594p27cb5Y2jB5Q==
```

**2단계: build.gradle.kts 설정**
```kotlin
import java.util.Properties

android {
    defaultConfig {
        val localProperties = Properties()
        val localPropertiesFile = rootProject.file("local.properties")
        if (localPropertiesFile.exists()) {
            localProperties.load(localPropertiesFile.inputStream())
        }
        
        buildConfigField("String", "OPEN_WEATHER_API_KEY", 
            "\"${localProperties.getProperty("OPEN_WEATHER_API_KEY", "YOUR_API_KEY_HERE")}\"")
        buildConfigField("String", "KMA_WEATHER_API_KEY", 
            "\"${localProperties.getProperty("KMA_WEATHER_API_KEY", "YOUR_API_KEY_HERE")}\"")
    }
    
    buildFeatures {
        buildConfig = true
    }
}
```

**3단계: .gitignore 설정**
```
# API Keys and sensitive data
local.properties
secrets.properties
api_keys.properties
```

### MVVM 아키텍처 구현

**WeatherApplication.kt - API 키 관리**
```kotlin
class WeatherApplication : Application() {
    companion object {
        val OPEN_WEATHER_API_KEY: String get() = BuildConfig.OPEN_WEATHER_API_KEY
        val KMA_WEATHER_API_KEY: String get() = BuildConfig.KMA_WEATHER_API_KEY
        val DEFAULT_API_MODE = ApiMode.KMA_WEATHER
        val DEFAULT_CITIES = listOf("서울", "부산", "인천")
    }
}
```

**WeatherRepository.kt - 데이터 계층**
```kotlin
class WeatherRepository(
    private val context: Context,
    private val weatherDao: WeatherDao,
    private val openWeatherApi: OpenWeatherApiService,
    private val kmaWeatherApi: KmaWeatherApiService
) {
    var apiMode: ApiMode = WeatherApplication.DEFAULT_API_MODE
    
    suspend fun fetchAndSaveWeatherData(cityName: String): WeatherData? {
        return withContext(Dispatchers.IO) {
            val weatherData = when (apiMode) {
                ApiMode.KMA_WEATHER -> fetchWeatherFromKma(cityName)
                ApiMode.OPEN_WEATHER -> fetchWeatherFromOpenWeather(cityName)
            }
            weatherData?.let { weatherDao.insertWeatherData(it) }
            weatherData
        }
    }
    
    private suspend fun fetchWeatherFromOpenWeather(cityName: String): WeatherData? {
        return try {
            // 한글 도시명을 영어로 변환
            val englishCityName = when(cityName) {
                "서울" -> "Seoul"
                "부산" -> "Busan"
                "인천" -> "Incheon"
                else -> cityName
            }
            
            val response = openWeatherApi.getCurrentWeather(
                cityName = englishCityName,
                apiKey = OpenWeatherApiService.API_KEY
            )
            
            if (response.isSuccessful) {
                response.body()?.toWeatherData()
            } else {
                null
            }
        } catch (e: Exception) {
            null
        }
    }
}
```

### API 서비스 구현

**OpenWeatherApiService.kt**
```kotlin
interface OpenWeatherApiService {
    @GET("weather")
    suspend fun getCurrentWeather(
        @Query("q") cityName: String,
        @Query("appid") apiKey: String,
        @Query("units") units: String = "metric",
        @Query("lang") lang: String = "kr"
    ): Response<OpenWeatherResponse>
    
    companion object {
        val API_KEY: String get() = WeatherApplication.OPEN_WEATHER_API_KEY
    }
}
```

**KmaWeatherApiService.kt**
```kotlin
interface KmaWeatherApiService {
    @GET("getUltraSrtNcst")
    suspend fun getCurrentWeather(
        @Query("ServiceKey") serviceKey: String,
        @Query("base_date") baseDate: String,
        @Query("base_time") baseTime: String,
        @Query("nx") nx: Int,
        @Query("ny") ny: Int
    ): Response<KmaWeatherResponse>
    
    companion object {
        val API_KEY: String get() = WeatherApplication.KMA_WEATHER_API_KEY
        
        object CityGrid {
            val CITIES = mapOf(
                "서울" to Pair(60, 127),
                "부산" to Pair(98, 76),
                "인천" to Pair(55, 124)
            )
        }
    }
}
```

### ViewModel 구현

**WeatherViewModel.kt - 교육용 단순화**
```kotlin
class WeatherViewModel(private val repository: WeatherRepository) : ViewModel() {
    // StateFlow 대신 LiveData 사용 (교육용 단순화)
    private val _weatherList = MutableLiveData<List<WeatherData>>()
    val weatherList: LiveData<List<WeatherData>> = _weatherList
    
    private val _isLoading = MutableLiveData<Boolean>()
    val isLoading: LiveData<Boolean> = _isLoading
    
    private val _apiMode = MutableLiveData(WeatherApplication.DEFAULT_API_MODE.displayName)
    val apiMode: LiveData<String> = _apiMode
    
    fun addCity(cityName: String) {
        if (cityName.isBlank()) {
            return
        }
        
        viewModelScope.launch {
            _isLoading.value = true
            val weatherData = repository.fetchAndSaveWeatherData(cityName.trim())
            _isLoading.value = false
        }
    }
    
    fun setApiMode(mode: ApiMode) {
        _apiMode.value = mode.displayName
        repository.apiMode = mode
        refreshWeatherData()  // API 전환 시 데이터 새로고침
    }
    
    private fun refreshWeatherData() {
        viewModelScope.launch {
            _isLoading.value = true
            
            // 기존 데이터 삭제 후 새로운 API로 재요청
            repository.deleteAllWeatherData()
            
            val currentCities = WeatherApplication.DEFAULT_CITIES
            currentCities.forEach { cityName ->
                repository.fetchAndSaveWeatherData(cityName)
            }
            
            _isLoading.value = false
        }
    }
}
```

### API 모드 전환 구현

**ApiMode.kt**
```kotlin
enum class ApiMode(val displayName: String) {
    KMA_WEATHER("KMA Weather"),
    OPEN_WEATHER("Open Weather")
}
```

**MainActivity.kt - 하단 네비게이션**
```kotlin
class MainActivity : AppCompatActivity() {
    private lateinit var binding: ActivityMainBinding
    private val viewModel: WeatherViewModel by viewModels()
    
    private fun setupBottomNavigation() {
        binding.bottomNavigation.setOnItemSelectedListener { item ->
            when (item.itemId) {
                R.id.navigation_kma -> {
                    viewModel.setApiMode(ApiMode.KMA_WEATHER)
                    true
                }
                R.id.navigation_openweather -> {
                    viewModel.setApiMode(ApiMode.OPEN_WEATHER)
                    true
                }
                else -> false
            }
        }
    }
    
    private fun observeViewModel() {
        viewModel.weatherList.observe(this) { weatherList ->
            adapter.submitList(weatherList)
        }
        
        viewModel.isLoading.observe(this) { isLoading ->
            binding.progressBar.visibility = if (isLoading) View.VISIBLE else View.GONE
        }
    }
}
```

### RecyclerView 구현 (교육용 단순화)

**WeatherAdapter.kt - DiffUtil 제거**
```kotlin
@SuppressLint("NotifyDataSetChanged")
class WeatherAdapter : RecyclerView.Adapter<WeatherAdapter.WeatherViewHolder>() {
    
    private var weatherList = listOf<WeatherData>()
    
    fun submitList(newList: List<WeatherData>) {
        weatherList = newList
        notifyDataSetChanged()  // 교육용 단순화
    }
    
    override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): WeatherViewHolder {
        val binding = ItemWeatherBinding.inflate(
            LayoutInflater.from(parent.context), parent, false
        )
        return WeatherViewHolder(binding)
    }
    
    override fun onBindViewHolder(holder: WeatherViewHolder, position: Int) {
        holder.bind(weatherList[position])
    }
    
    override fun getItemCount() = weatherList.size
    
    class WeatherViewHolder(
        private val binding: ItemWeatherBinding
    ) : RecyclerView.ViewHolder(binding.root) {
        
        fun bind(weather: WeatherData) {
            binding.apply {
                textCityName.text = weather.cityName
                textTemperature.text = "${weather.temperature.toInt()}°C"
                textDescription.text = weather.description
                textHumidity.text = "습도: ${weather.humidity}%"
                textTimestamp.text = SimpleDateFormat("MM월 dd일 HH:mm", Locale.KOREAN)
                    .format(Date(weather.timestamp))
            }
        }
    }
}
```

#### MainActivity.kt
```kotlin
package com.example.week4myweather.ui

import android.os.Bundle
import android.view.View
import android.widget.Toast
import androidx.activity.viewModels
import androidx.appcompat.app.AppCompatActivity
import androidx.lifecycle.lifecycleScope
import androidx.recyclerview.widget.LinearLayoutManager
import com.example.week4myweather.R
import com.example.week4myweather.data.local.WeatherDatabase
import com.example.week4myweather.data.repository.WeatherRepository
import com.example.week4myweather.data.remote.WeatherApiService
import com.example.week4myweather.databinding.ActivityMainBinding
import com.example.week4myweather.utils.NetworkState
import kotlinx.coroutines.launch
import retrofit2.Retrofit
import retrofit2.converter.gson.GsonConverterFactory

class MainActivity : AppCompatActivity() {
    
    private lateinit var binding: ActivityMainBinding
    private lateinit var weatherAdapter: WeatherAdapter
    private val viewModel: WeatherViewModel by viewModels {
        val database = WeatherDatabase.getDatabase(this)
        val apiService = Retrofit.Builder()
            .baseUrl(WeatherApiService.BASE_URL)
            .addConverterFactory(GsonConverterFactory.create())
            .build()
            .create(WeatherApiService::class.java)
        val repository = WeatherRepository(database.weatherDao(), apiService)
        WeatherViewModelFactory(repository, getString(R.string.api_key))
    }
    
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        binding = ActivityMainBinding.inflate(layoutInflater)
        setContentView(binding.root)
        
        setupRecyclerView()
        setupClickListeners()
        observeViewModel()
    }
    
    private fun setupRecyclerView() {
        weatherAdapter = WeatherAdapter { weather ->
            viewModel.deleteWeather(weather)
        }
        
        binding.recyclerViewWeather.apply {
            adapter = weatherAdapter
            layoutManager = LinearLayoutManager(this@MainActivity)
        }
    }
    
    private fun setupClickListeners() {
        binding.buttonSearch.setOnClickListener {
            val cityName = binding.editTextCity.text.toString()
            viewModel.searchWeather(cityName)
        }
        
        binding.buttonRefresh.setOnClickListener {
            viewModel.loadAllWeather()
        }
    }
    
    private fun observeViewModel() {
        // 날씨 목록 관찰
        lifecycleScope.launch {
            viewModel.weatherList.collect { weatherList ->
                weatherAdapter.submitList(weatherList)
                binding.textEmptyState.visibility = 
                    if (weatherList.isEmpty()) View.VISIBLE else View.GONE
            }
        }
        
        // 네트워크 상태 관찰
        lifecycleScope.launch {
            viewModel.networkState.collect { state ->
                when (state) {
                    is NetworkState.Loading -> {
                        binding.progressBar.visibility = View.VISIBLE
                        binding.buttonSearch.isEnabled = false
                    }
                    is NetworkState.Success -> {
                        binding.progressBar.visibility = View.GONE
                        binding.buttonSearch.isEnabled = true
                        binding.editTextCity.text.clear()
                        Toast.makeText(this@MainActivity, 
                            "날씨 정보를 가져왔습니다", Toast.LENGTH_SHORT).show()
                        viewModel.clearNetworkState()
                    }
                    is NetworkState.Error -> {
                        binding.progressBar.visibility = View.GONE
                        binding.buttonSearch.isEnabled = true
                        Toast.makeText(this@MainActivity, 
                            state.message, Toast.LENGTH_LONG).show()
                        viewModel.clearNetworkState()
                    }
                    null -> {
                        binding.progressBar.visibility = View.GONE
                        binding.buttonSearch.isEnabled = true
                    }
                }
            }
        }
    }
}
```

### 2.6 레이아웃 구현

#### activity_main.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:padding="16dp">
    
    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="horizontal"
        android:layout_marginBottom="16dp">
        
        <EditText
            android:id="@+id/editTextCity"
            android:layout_width="0dp"
            android:layout_height="wrap_content"
            android:layout_weight="1"
            android:hint="도시 이름 입력 (예: Seoul)"
            android:inputType="text"
            android:imeOptions="actionSearch" />
        
        <Button
            android:id="@+id/buttonSearch"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="검색"
            android:layout_marginStart="8dp" />
            
    </LinearLayout>
    
    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="horizontal"
        android:layout_marginBottom="16dp">
        
        <Button
            android:id="@+id/buttonRefresh"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="새로고침"
            style="@style/Widget.Material3.Button.OutlinedButton" />
        
        <ProgressBar
            android:id="@+id/progressBar"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginStart="16dp"
            android:visibility="gone" />
            
    </LinearLayout>
    
    <TextView
        android:id="@+id/textEmptyState"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="날씨 정보가 없습니다.\n도시 이름을 검색해보세요!"
        android:textAlignment="center"
        android:textSize="16sp"
        android:layout_marginTop="32dp"
        android:visibility="gone" />
    
    <androidx.recyclerview.widget.RecyclerView
        android:id="@+id/recyclerViewWeather"
        android:layout_width="match_parent"
        android:layout_height="0dp"
        android:layout_weight="1" />
        
</LinearLayout>
```

#### item_weather.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<com.google.android.material.card.MaterialCardView
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:layout_margin="8dp"
    app:cardCornerRadius="12dp"
    app:cardElevation="4dp">
    
    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="vertical"
        android:padding="16dp">
        
        <LinearLayout
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:orientation="horizontal"
            android:gravity="center_vertical">
            
            <LinearLayout
                android:layout_width="0dp"
                android:layout_height="wrap_content"
                android:layout_weight="1"
                android:orientation="vertical">
                
                <TextView
                    android:id="@+id/textCityName"
                    android:layout_width="wrap_content"
                    android:layout_height="wrap_content"
                    android:text="서울"
                    android:textSize="20sp"
                    android:textStyle="bold" />
                
                <TextView
                    android:id="@+id/textDescription"
                    android:layout_width="wrap_content"
                    android:layout_height="wrap_content"
                    android:text="맑음"
                    android:textSize="14sp"
                    android:textColor="#666666" />
                    
            </LinearLayout>
            
            <TextView
                android:id="@+id/textTemperature"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:text="25°C"
                android:textSize="32sp"
                android:textStyle="bold"
                android:textColor="@color/design_default_color_primary" />
                
        </LinearLayout>
        
        <View
            android:layout_width="match_parent"
            android:layout_height="1dp"
            android:background="#E0E0E0"
            android:layout_marginVertical="12dp" />
        
        <LinearLayout
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:orientation="horizontal">
            
            <LinearLayout
                android:layout_width="0dp"
                android:layout_height="wrap_content"
                android:layout_weight="1"
                android:orientation="vertical">
                
                <TextView
                    android:id="@+id/textHumidity"
                    android:layout_width="wrap_content"
                    android:layout_height="wrap_content"
                    android:text="습도: 60%"
                    android:textSize="12sp" />
                
                <TextView
                    android:id="@+id/textPressure"
                    android:layout_width="wrap_content"
                    android:layout_height="wrap_content"
                    android:text="기압: 1013hPa"
                    android:textSize="12sp" />
                
                <TextView
                    android:id="@+id/textWindSpeed"
                    android:layout_width="wrap_content"
                    android:layout_height="wrap_content"
                    android:text="풍속: 2.1m/s"
                    android:textSize="12sp" />
                    
            </LinearLayout>
            
            <LinearLayout
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:orientation="vertical"
                android:gravity="end">
                
                <TextView
                    android:id="@+id/textTimestamp"
                    android:layout_width="wrap_content"
                    android:layout_height="wrap_content"
                    android:text="08월 10일 14:30"
                    android:textSize="11sp"
                    android:textColor="#999999" />
                
                <Button
                    android:id="@+id/buttonDelete"
                    android:layout_width="wrap_content"
                    android:layout_height="32dp"
                    android:text="삭제"
                    android:textSize="11sp"
                    android:layout_marginTop="4dp"
                    style="@style/Widget.Material3.Button.TextButton" />
                    
            </LinearLayout>
            
        </LinearLayout>
        
    </LinearLayout>
    
</com.google.android.material.card.MaterialCardView>
```

### 2.7 build.gradle.kts 의존성 추가

```kotlin
dependencies {
    implementation(libs.androidx.core.ktx)
    implementation(libs.androidx.appcompat)
    implementation(libs.material)
    
    // Room Database
    implementation("androidx.room:room-runtime:2.6.1")
    implementation("androidx.room:room-ktx:2.6.1")
    kapt("androidx.room:room-compiler:2.6.1")
    
    // Retrofit for API calls
    implementation("com.squareup.retrofit2:retrofit:2.9.0")
    implementation("com.squareup.retrofit2:converter-gson:2.9.0")
    implementation("com.squareup.okhttp3:logging-interceptor:4.12.0")
    
    // ViewModel and LiveData
    implementation("androidx.lifecycle:lifecycle-viewmodel-ktx:2.7.0")
    implementation("androidx.lifecycle:lifecycle-livedata-ktx:2.7.0")
    
    // Coroutines
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-core:1.7.3")
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-android:1.7.3")
    
    // RecyclerView
    implementation("androidx.recyclerview:recyclerview:1.3.2")
    
    testImplementation(libs.junit)
    androidTestImplementation(libs.androidx.junit)
    androidTestImplementation(libs.androidx.espresso.core)
}

// build.gradle.kts (app level) 상단에 추가
plugins {
    alias(libs.plugins.android.application)
    alias(libs.plugins.kotlin.android)
    kotlin("kapt") // Room annotation processor를 위해 추가
}
```

### 2.8 API 키 설정

#### strings.xml
```xml
<resources>
    <string name="app_name">My Weather</string>
    <!-- OpenWeatherMap API 키를 여기에 입력 -->
    <string name="api_key">YOUR_API_KEY_HERE</string>
</resources>
```

#### AndroidManifest.xml 권한 추가
```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
```

---

## 3. 과제피드백 (20분)

### 주요 구현 포인트와 문제 해결

#### API 키 보안 관리 이슈

**문제점: API 키 하드코딩**
```kotlin
// 잘못된 예시 ❌
const val OPEN_WEATHER_API_KEY = "89cc26cae4fe23afe104f26d4d696f4f"
// → Git에 노출, 보안 위험
```

**해결책: local.properties + BuildConfig**
```kotlin
// 올바른 예시 ✅
// 1. local.properties (Git 제외)
OPEN_WEATHER_API_KEY=89cc26cae4fe23afe104f26d4d696f4f

// 2. build.gradle.kts
buildConfigField("String", "OPEN_WEATHER_API_KEY", 
    "\"${localProperties.getProperty("OPEN_WEATHER_API_KEY", "YOUR_API_KEY_HERE")}\"")

// 3. 코드에서 사용
val apiKey = BuildConfig.OPEN_WEATHER_API_KEY
```

#### Memory Leak 방지

**문제: Static 인스턴스 패턴**
```kotlin
// 잘못된 예시 ❌ - 메모리 누수 위험
class WeatherRepository {
    companion object {
        @Volatile
        private var INSTANCE: WeatherRepository? = null
        
        fun getInstance(context: Context): WeatherRepository {
            return INSTANCE ?: synchronized(this) {
                WeatherRepository(context).also { INSTANCE = it }
            }
        }
    }
}
```

**해결: Application Context 사용**
```kotlin
// 올바른 예시 ✅
class MainActivity : AppCompatActivity() {
    private val viewModel: WeatherViewModel by viewModels {
        val repository = WeatherRepository(
            context = applicationContext,  // Activity context 대신
            weatherDao = database.weatherDao()
        )
        WeatherViewModelFactory(repository)
    }
}
```

#### 네트워크 에러 처리

**문제: 예외 처리 부족**
```kotlin
// 잘못된 예시 ❌
private suspend fun fetchWeatherFromOpenWeather(cityName: String): WeatherData? {
    val response = openWeatherApi.getCurrentWeather(cityName, API_KEY)
    return response.body()?.toWeatherData()  // 예외 발생 시 앱 크래시
}
```

**해결: try-catch와 로깅**
```kotlin
// 올바른 예시 ✅
private suspend fun fetchWeatherFromOpenWeather(cityName: String): WeatherData? {
    return try {
        val response = openWeatherApi.getCurrentWeather(cityName, API_KEY)
        if (response.isSuccessful) {
            response.body()?.toWeatherData()
        } else {
            Log.e(TAG, "API error: ${response.code()}")
            null
        }
    } catch (e: Exception) {
        Log.e(TAG, "Network exception", e)
        null
    }
}
```

#### 한글 도시명 처리

**문제: OpenWeather API 한글 지원 부족**
```kotlin
// 문제: 한글 도시명을 그대로 전송
val response = openWeatherApi.getCurrentWeather("서울", apiKey)
// → API에서 인식 불가
```

**해결: 영어 도시명 매핑**
```kotlin
// 해결: 한글→영어 변환
val englishCityName = when(cityName) {
    "서울" -> "Seoul"
    "부산" -> "Busan"
    "인천" -> "Incheon"
    else -> cityName
}
val response = openWeatherApi.getCurrentWeather(englishCityName, apiKey)
```

#### 교육용 단순화 선택

**StateFlow → LiveData 단순화**
```kotlin
// 원래 복잡한 방식
private val _weatherList = MutableStateFlow<List<WeatherData>>(emptyList())
val weatherList: StateFlow<List<WeatherData>> = _weatherList

// 교육용 단순화
private val _weatherList = MutableLiveData<List<WeatherData>>()
val weatherList: LiveData<List<WeatherData>> = _weatherList
```

**ListAdapter + DiffUtil → RecyclerView.Adapter 단순화**
```kotlin
// 원래 복잡한 방식
class WeatherAdapter : ListAdapter<WeatherData, WeatherViewHolder>(WeatherDiffCallback())

// 교육용 단순화
@SuppressLint("NotifyDataSetChanged")
class WeatherAdapter : RecyclerView.Adapter<WeatherViewHolder>() {
    fun submitList(newList: List<WeatherData>) {
        weatherList = newList
        notifyDataSetChanged()  // 교육용 단순화
    }
}
```

#### API 전환 시 데이터 동기화

**문제: API 전환해도 동일한 데이터**
```kotlin
// 문제: 기존 데이터를 그대로 표시
fun setApiMode(mode: ApiMode) {
    repository.apiMode = mode
    // 기존 데이터가 그대로 남아있음
}
```

**해결: 데이터 완전 새로고침**
```kotlin
// 해결: 기존 데이터 삭제 후 재요청
fun setApiMode(mode: ApiMode) {
    repository.apiMode = mode
    refreshWeatherData()  // 전체 데이터 새로고침
}

private fun refreshWeatherData() {
    viewModelScope.launch {
        repository.deleteAllWeatherData()  // 기존 데이터 삭제
        // 새 API로 재요청
        DEFAULT_CITIES.forEach { cityName ->
            repository.fetchAndSaveWeatherData(cityName)
        }
    }
}
```

#### Room Database 최적화

**중복 ID 생성 문제**
```kotlin
// 문제: API 모드 구분 없는 ID
val id = "${cityName}_${System.currentTimeMillis()}"
// → API 전환 시 중복 데이터 발생
```

**해결: API 모드 포함 ID**
```kotlin
// 해결: API 모드를 ID에 포함
val id = "${apiMode.name}_${cityName}_${System.currentTimeMillis()}"
// → KMA_WEATHER_서울_1234567890
// → OPEN_WEATHER_서울_1234567891
```

**오래된 데이터 정리**
```kotlin
// 데이터베이스 성능 최적화
val sevenDaysAgo = System.currentTimeMillis() - (7 * 24 * 60 * 60 * 1000L)
weatherDao.deleteOldWeatherData(sevenDaysAgo)

// 최신 데이터만 조회
@Query("SELECT * FROM weather_data WHERE cityName = :cityName ORDER BY timestamp DESC LIMIT 1")
suspend fun getWeatherByCity(cityName: String): WeatherData?
```

#### 사용자 경험 개선

**로딩 상태와 에러 표시**
```kotlin
// 로딩 상태 표시로 UX 향상
viewModel.isLoading.observe(this) { isLoading ->
    binding.progressBar.visibility = if (isLoading) View.VISIBLE else View.GONE
    binding.buttonAddCity.isEnabled = !isLoading  // 중복 요청 방지
}

// 에러 메시지 표시
viewModel.errorMessage.observe(this) { error ->
    error?.let {
        Toast.makeText(this, it, Toast.LENGTH_LONG).show()
        viewModel.clearMessages()
    }
}
```

**빈 상태 처리**
```kotlin
// 초기 상태일 때 안내 메시지
viewModel.weatherList.observe(this) { weatherList ->
    adapter.submitList(weatherList)
    binding.textEmptyMessage.visibility = 
        if (weatherList.isEmpty()) View.VISIBLE else View.GONE
}
```

**네트워크 상태 확인**
```kotlin
// NetworkUtil.kt
object NetworkUtil {
    fun isNetworkAvailable(context: Context): Boolean {
        val connectivityManager = context.getSystemService(Context.CONNECTIVITY_SERVICE) 
            as ConnectivityManager
        val network = connectivityManager.activeNetwork ?: return false
        val capabilities = connectivityManager.getNetworkCapabilities(network) ?: return false
        return capabilities.hasCapability(NetworkCapabilities.NET_CAPABILITY_INTERNET)
    }
}

// Repository에서 사용
if (!NetworkUtil.isNetworkAvailable(context)) {
    Log.e(TAG, "Network not available")
    return null
}
```

---

## 4. Q&A (10분)

### 자주 묻는 질문들

#### Q1: API 키가 앱에 포함되어도 안전한가요?
**A:** 
- BuildConfig는 디컴파일 시 노출 가능
- 더 안전한 방법: 서버에서 API 호출 후 결과만 전달  
- 실습용으로는 BuildConfig 방식 적합
- 상용 앱에서는 API 키 서버 관리 필수

#### Q2: local.properties 파일을 실수로 커밋하면?
**A:**
```bash
# Git에서 파일 제거 (로컬은 유지)
git rm --cached local.properties

# .gitignore 확인
echo "local.properties" >> .gitignore

# 커밋
git add .gitignore
git commit -m "Remove API keys from version control"
```

#### Q3: KMA API와 OpenWeather API 차이점은?
**A:**
- **KMA API**: 한국 기상청, 격자 좌표 시스템, 한글 날씨 상태
- **OpenWeather API**: 글로벌 서비스, 도시명 기반, 다국어 지원
- **선택 기준**: 서비스 지역, 데이터 정확도, 사용량 제한

#### Q4: 왜 StateFlow 대신 LiveData를 사용했나요?
**A:**
- **교육 목적**: 개념 이해 우선, 복잡성 최소화
- **LiveData 장점**: 생명주기 자동 관리, 간단한 사용법
- **StateFlow 장점**: Coroutines 통합, Flow 연산자 활용
- **실무에서는**: StateFlow + Compose 권장

#### Q5: Room Database를 사용하는 이유는?
**A:**
- **오프라인 지원**: 네트워크 없어도 이전 데이터 표시
- **캐싱**: API 호출 횟수 제한 대응  
- **타입 안전성**: SQLite보다 컴파일 타임 검증
- **편의성**: SQL 쿼리 자동 검증, 객체 매핑

#### Q6: 네트워크 에러 처리가 중요한 이유는?
**A:**
```kotlin
// 사용자 경험 측면
- 앱 크래시 방지
- 명확한 에러 메시지 제공
- 재시도 기능 제공

// 개발자 측면  
- 로그를 통한 디버깅
- API 상태 모니터링
- 서비스 품질 향상
```

#### Q7: 팀 개발할 때 API 키는 어떻게 공유하나요?
**A:**
```bash
# 1. local.properties.example 파일 생성 (Git에 포함)
OPEN_WEATHER_API_KEY=YOUR_OPENWEATHER_API_KEY_HERE
KMA_WEATHER_API_KEY=YOUR_KMA_API_KEY_HERE

# 2. 팀원들에게 안내
# "local.properties.example을 local.properties로 복사하고
# 각자의 API 키를 입력하세요"

# 3. 슬랙/이메일로 API 키 개별 공유
# (공개 채널에는 절대 올리지 말 것)
```

#### Q8: MVVM 패턴의 장점은 무엇인가요?
**A:**
- **관심사 분리**: View와 비즈니스 로직 분리
- **테스트 용이성**: ViewModel 단위 테스트 가능
- **재사용성**: ViewModel 여러 View에서 재사용
- **생명주기 관리**: 메모리 누수 방지
- **데이터 바인딩**: 반응형 UI 업데이트

---

## 핵심 키워드

**API 보안**: local.properties, BuildConfig, .gitignore
**MVVM 패턴**: Repository, ViewModel, LiveData
**Weather API**: KMA 기상청, OpenWeather, API 키 관리
**Room Database**: 오프라인 저장, 캐싱, 데이터 지속성
**Retrofit**: REST API, JSON 파싱, Coroutines
**에러 처리**: try-catch, 네트워크 상태, 사용자 경험