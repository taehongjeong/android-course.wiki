# Android 개발 5주차 강의노트
## 문서 스캐너 앱 만들기

**날짜:** 2025년 8월 17일  
**강의 목표:** CameraX API를 활용한 문서 스캐너 앱 제작 및 고급 이미지 처리

---

## 📱 수업 개요

### 이번 주 학습 내용
- **CameraX API**: 최신 카메라 프레임워크 활용
- **런타임 권한 처리**: ActivityResultContracts 사용
- **이미지 회전 보정**: EXIF 데이터 처리
- **파일 시스템 관리**: 앱 내부 저장소 및 MediaStore 활용
- **전체 화면 UI**: Immersive Mode 구현

### 수업 구성
1. **실무이론 (10분)**: CameraX API 핵심 개념
2. **과제이론 (20분)**: 스캐너 앱 구현 방법
3. **과제피드백 (20분)**: 실제 구현 시 발생하는 문제 해결
4. **Q&A (10분)**: 질의응답

---

## 1. 실무이론 (10분)

### CameraX vs Camera2 API

#### 기존 Camera2 API의 문제점
- 복잡한 초기화 과정
- 수많은 콜백과 상태 관리
- 기기별 호환성 문제
- 수동 최적화 필요

#### CameraX의 장점
- **간단한 API**: Use Case 기반 접근
- **자동 최적화**: 기기별 자동 설정
- **생명주기 인식**: Lifecycle-aware 컴포넌트
- **확장성**: Extensions API로 기능 확장

### CameraX 핵심 컴포넌트

```kotlin
// 3가지 주요 Use Case
val preview = Preview.Builder().build()        // 미리보기
val imageCapture = ImageCapture.Builder().build() // 사진 촬영
val imageAnalysis = ImageAnalysis.Builder().build() // 이미지 분석
```

### Android 권한 시스템 진화

#### 기존 방식 (deprecated)
```kotlin
// requestPermissions() 사용
requestPermissions(arrayOf(Manifest.permission.CAMERA), REQUEST_CODE)
```

#### 현대적 방식 (ActivityResultContracts)
```kotlin
val cameraPermissionLauncher = registerForActivityResult(
    ActivityResultContracts.RequestPermission()
) { isGranted ->
    if (isGranted) startCamera()
}
```

---

## 2. 과제이론 (20분)

### 프로젝트 구조

```
Project1MyScanner/
├── CameraActivity.kt      ← 카메라 촬영 화면
├── MainActivity.kt         ← 메인 화면 (Navigation Host)
├── fragment/
│   └── HomeFragment.kt    ← 스캔 문서 목록
├── adapter/
│   └── PhotoAdapter.kt    ← RecyclerView 어댑터
└── res/
    ├── layout/
    │   ├── activity_camera.xml
    │   ├── fragment_home.xml
    │   └── item_photo.xml
    └── xml/
        └── file_paths.xml ← FileProvider 경로 설정
```

### 1단계: CameraX 초기화

```kotlin
private fun startCamera() {
    val cameraProviderFuture = ProcessCameraProvider.getInstance(this)
    
    cameraProviderFuture.addListener({
        val cameraProvider = cameraProviderFuture.get()
        
        // Preview 설정
        val preview = Preview.Builder()
            .build()
            .also {
                it.surfaceProvider = binding.previewView.surfaceProvider
            }
        
        // ImageCapture 설정 - 회전 보정 추가
        imageCapture = ImageCapture.Builder()
            .setCaptureMode(ImageCapture.CAPTURE_MODE_MAXIMIZE_QUALITY)
            .setTargetRotation(windowManager.defaultDisplay.rotation)
            .build()
        
        // 카메라 선택 (후면)
        val cameraSelector = CameraSelector.DEFAULT_BACK_CAMERA
        
        // 카메라 바인딩
        cameraProvider.unbindAll()
        camera = cameraProvider.bindToLifecycle(
            this, cameraSelector, preview, imageCapture
        )
    }, ContextCompat.getMainExecutor(this))
}
```

### 2단계: 전체 화면 몰입형 모드

```kotlin
private fun setupFullScreen() {
    if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.R) {
        window.setDecorFitsSystemWindows(false)
        window.insetsController?.let {
            it.hide(WindowInsets.Type.statusBars() or 
                   WindowInsets.Type.navigationBars())
            it.systemBarsBehavior = 
                WindowInsetsController.BEHAVIOR_SHOW_TRANSIENT_BARS_BY_SWIPE
        }
    }
}
```

### 3단계: 사진 촬영 및 저장

```kotlin
private fun takePhoto() {
    val imageCapture = imageCapture ?: return
    
    // 파일명 생성
    val name = SimpleDateFormat("yyyy-MM-dd-HHmmss", Locale.KOREA)
        .format(System.currentTimeMillis())
    
    // 앱 내부 저장소에 저장
    val photosDir = File(filesDir, "photos")
    if (!photosDir.exists()) {
        photosDir.mkdirs()
    }
    val photoFile = File(photosDir, "SCAN_$name.jpg")
    
    val outputOptions = ImageCapture.OutputFileOptions.Builder(photoFile).build()
    
    imageCapture.takePicture(
        outputOptions,
        ContextCompat.getMainExecutor(this),
        object : ImageCapture.OnImageSavedCallback {
            override fun onImageSaved(output: ImageCapture.OutputFileResults) {
                // 이미지 회전 보정
                correctImageOrientation(photoFile)
                
                // MediaStore에도 저장 (갤러리 표시용)
                saveToMediaStore(photoFile)
                
                Toast.makeText(this@CameraActivity, 
                    "사진이 저장되었습니다", Toast.LENGTH_SHORT).show()
            }
            
            override fun onError(exception: ImageCaptureException) {
                Log.e(TAG, "사진 저장 실패", exception)
            }
        }
    )
}
```

### 4단계: EXIF 기반 이미지 회전 보정

```kotlin
private fun correctImageOrientation(photoFile: File) {
    try {
        val exif = ExifInterface(photoFile.absolutePath)
        val orientation = exif.getAttributeInt(
            ExifInterface.TAG_ORIENTATION,
            ExifInterface.ORIENTATION_NORMAL
        )
        
        val bitmap = BitmapFactory.decodeFile(photoFile.absolutePath)
        val rotatedBitmap = when (orientation) {
            ExifInterface.ORIENTATION_ROTATE_90 -> rotateBitmap(bitmap, 90f)
            ExifInterface.ORIENTATION_ROTATE_180 -> rotateBitmap(bitmap, 180f)
            ExifInterface.ORIENTATION_ROTATE_270 -> rotateBitmap(bitmap, 270f)
            else -> bitmap
        }
        
        // 회전된 이미지 저장
        if (rotatedBitmap != bitmap) {
            FileOutputStream(photoFile).use { out ->
                rotatedBitmap.compress(Bitmap.CompressFormat.JPEG, 95, out)
            }
            rotatedBitmap.recycle()
        }
        bitmap.recycle()
    } catch (e: Exception) {
        Log.e(TAG, "이미지 회전 보정 실패", e)
    }
}

private fun rotateBitmap(bitmap: Bitmap, degrees: Float): Bitmap {
    val matrix = Matrix().apply { postRotate(degrees) }
    return Bitmap.createBitmap(bitmap, 0, 0, 
        bitmap.width, bitmap.height, matrix, true)
}
```

### 5단계: MediaStore 저장 (Android 10+)

```kotlin
private fun saveToMediaStore(photoFile: File) {
    val contentValues = ContentValues().apply {
        put(MediaStore.Images.Media.DISPLAY_NAME, photoFile.name)
        put(MediaStore.Images.Media.MIME_TYPE, "image/jpeg")
        put(MediaStore.Images.Media.DATE_ADDED, System.currentTimeMillis() / 1000)
        
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.Q) {
            put(MediaStore.Images.Media.RELATIVE_PATH, "Pictures/MyScanner")
            put(MediaStore.Images.Media.IS_PENDING, 1)
        }
    }
    
    val uri = contentResolver.insert(
        MediaStore.Images.Media.EXTERNAL_CONTENT_URI, 
        contentValues
    )
    
    uri?.let {
        contentResolver.openOutputStream(it)?.use { outputStream ->
            FileInputStream(photoFile).use { inputStream ->
                inputStream.copyTo(outputStream)
            }
        }
        
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.Q) {
            contentValues.clear()
            contentValues.put(MediaStore.Images.Media.IS_PENDING, 0)
            contentResolver.update(uri, contentValues, null, null)
        }
    }
}
```

### 6단계: FileProvider 설정

#### AndroidManifest.xml
```xml
<provider
    android:name="androidx.core.content.FileProvider"
    android:authorities="${applicationId}.fileprovider"
    android:exported="false"
    android:grantUriPermissions="true">
    <meta-data
        android:name="android.support.FILE_PROVIDER_PATHS"
        android:resource="@xml/file_paths" />
</provider>
```

#### file_paths.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<paths>
    <files-path name="photos" path="photos/" />
</paths>
```

---

## 3. 과제피드백 (20분)

### 자주 발생하는 오류와 해결책

#### 1. 권한 거부 처리
```kotlin
private fun checkCameraPermission() {
    when {
        ContextCompat.checkSelfPermission(this, CAMERA) == PERMISSION_GRANTED -> {
            startCamera()
        }
        shouldShowRequestPermissionRationale(CAMERA) -> {
            // 권한 설명 다이얼로그 표시
            showPermissionRationale()
        }
        else -> {
            cameraPermissionLauncher.launch(CAMERA)
        }
    }
}
```

#### 2. 메모리 부족 문제
```kotlin
// BitmapFactory.Options로 메모리 효율적 로딩
val options = BitmapFactory.Options().apply {
    inJustDecodeBounds = true
    BitmapFactory.decodeFile(photoPath, this)
    
    // 적절한 샘플 크기 계산
    inSampleSize = calculateInSampleSize(this, reqWidth, reqHeight)
    inJustDecodeBounds = false
}
val bitmap = BitmapFactory.decodeFile(photoPath, options)
```

#### 3. 카메라 초기화 실패
```kotlin
try {
    cameraProvider.bindToLifecycle(...)
} catch (exc: Exception) {
    Log.e(TAG, "카메라 바인딩 실패", exc)
    // 대체 동작 또는 사용자 알림
    Toast.makeText(this, "카메라를 시작할 수 없습니다", Toast.LENGTH_SHORT).show()
}
```

#### 4. RecyclerView에서 이미지 표시
```kotlin
// Glide를 사용한 효율적 이미지 로딩
class PhotoAdapter : RecyclerView.Adapter<PhotoAdapter.ViewHolder>() {
    
    override fun onBindViewHolder(holder: ViewHolder, position: Int) {
        val photo = photos[position]
        
        Glide.with(holder.itemView.context)
            .load(photo)
            .centerCrop()
            .placeholder(R.drawable.placeholder)
            .into(holder.binding.ivPhoto)
    }
}
```

### 성능 최적화 팁

#### 카메라 리소스 관리
- **적절한 해제**: onDestroy()에서 카메라 리소스 해제
- **백그라운드 처리**: ExecutorService 사용
- **메모리 캐시**: Glide의 캐싱 메커니즘 활용

```kotlin
override fun onDestroy() {
    super.onDestroy()
    cameraExecutor.shutdown()
}
```

---

## 4. Q&A (10분)

### Q1: CameraX와 Camera2 중 어떤 것을 선택해야 하나요?
- **CameraX 선택**: 대부분의 일반적인 사용 사례
- **Camera2 선택**: 극도로 세밀한 제어가 필요한 경우
- **추천**: 99% 경우 CameraX가 적합

### Q2: 전면/후면 카메라 전환은 어떻게 하나요?
```kotlin
private fun switchCamera() {
    lensFacing = if (lensFacing == CameraSelector.LENS_FACING_BACK) {
        CameraSelector.LENS_FACING_FRONT
    } else {
        CameraSelector.LENS_FACING_BACK
    }
    startCamera() // 카메라 재시작
}
```

### Q3: 촬영한 이미지 품질을 높이려면?
```kotlin
imageCapture = ImageCapture.Builder()
    .setCaptureMode(ImageCapture.CAPTURE_MODE_MAXIMIZE_QUALITY) // 품질 우선
    .setJpegQuality(100) // JPEG 품질 100%
    .build()
```

### Q4: 실시간 이미지 분석은 어떻게 구현하나요?
```kotlin
private val imageAnalyzer = ImageAnalysis.Builder()
    .build()
    .also {
        it.setAnalyzer(cameraExecutor, { imageProxy ->
            // ML Kit, OpenCV 등으로 이미지 분석
            processImage(imageProxy)
            imageProxy.close()
        })
    }
```

---

## 핵심 개념 정리

### 새로 배운 기술
- **CameraX API**: 최신 카메라 프레임워크
- **ActivityResultContracts**: 현대적 권한 처리
- **EXIF Interface**: 이미지 메타데이터 처리
- **FileProvider**: 안전한 파일 공유
- **Scoped Storage**: Android 10+ 저장소 정책

### 이전 주차와의 차이점

| 구분 | 1-4주차 | 5주차 (CameraX) |
|------|---------|----------------|
| 데이터 저장 | SharedPreferences, Room | 파일 시스템, MediaStore |
| 권한 처리 | 기본 권한 | 런타임 권한, ActivityResultContracts |
| UI 복잡도 | 일반 레이아웃 | 전체 화면, 몰입형 모드 |
| 외부 라이브러리 | Retrofit, Gson | CameraX, Glide |
| 리소스 관리 | 메모리 위주 | 카메라 하드웨어, 대용량 이미지 |

### 실무 적용 포인트
- **문서 스캔**: PDF 변환 기능 추가 가능
- **OCR 연동**: ML Kit으로 텍스트 인식
- **클라우드 백업**: Firebase Storage 연동
- **이미지 편집**: 자르기, 회전, 필터 기능
- **다중 페이지**: 여러 장을 하나의 문서로 병합