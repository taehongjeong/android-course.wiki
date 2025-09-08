# Android 개발 6주차 강의노트
## 실시간 이미지 분석과 문서 처리

**날짜:** 2025년 8월 24일  
**강의 목표:** ImageAnalysis API를 활용한 실시간 문서 처리 및 이미지 분석 기술

---

## 📱 수업 개요

### 이번 주 학습 내용
- **ImageAnalysis API**: 실시간 프레임 분석
- **이미지 처리 알고리즘**: 그레이스케일, 대비 향상, 엣지 검출
- **문서 처리**: Sobel 필터를 활용한 문서 윤곽 검출
- **성능 최적화**: 프레임 스킵, 메모리 관리
- **YUV 이미지 변환**: CameraX ImageProxy 처리

### 수업 구성
1. **실무이론 (10분)**: ImageAnalysis 개념과 실시간 처리
2. **과제이론 (20분)**: 문서 스캔 처리 구현
3. **과제피드백 (20분)**: 성능 문제 해결 방법
4. **Q&A (10분)**: 질의응답

---

## 1. 실무이론 (10분)

### ImageAnalysis vs ImageCapture

#### ImageCapture (5주차에서 학습)
- **용도**: 고품질 사진 저장
- **빈도**: 사용자 액션 기반 (버튼 클릭)
- **성능**: 고해상도, 품질 중심
- **메모리**: 순간적 큰 메모리 사용

#### ImageAnalysis (6주차 핵심)
- **용도**: 실시간 프레임 분석
- **빈도**: 초당 30프레임 연속 처리
- **성능**: 속도와 효율성 중심
- **메모리**: 지속적 메모리 관리 필요

### CameraX의 3가지 Use Case 완성

```kotlin
// 5주차: Preview + ImageCapture
val preview = Preview.Builder().build()
val imageCapture = ImageCapture.Builder().build()

// 6주차 추가: ImageAnalysis
val imageAnalysis = ImageAnalysis.Builder()
    .setBackpressureStrategy(ImageAnalysis.STRATEGY_KEEP_ONLY_LATEST)
    .build()

// 세 개 모두 바인딩
cameraProvider.bindToLifecycle(
    this, cameraSelector, preview, imageCapture, imageAnalysis
)
```

### 백프레셰 전략 (Backpressure Strategy)

#### STRATEGY_KEEP_ONLY_LATEST (권장)
- 최신 프레임만 유지
- 이전 프레임 자동 폐기
- 실시간 처리에 적합

#### STRATEGY_BLOCK_PRODUCER
- 분석 완료까지 대기
- 모든 프레임 처리 보장
- 지연 발생 가능

### 이미지 처리 알고리즘 기초

#### 컴퓨터 비전 파이프라인
1. **전처리**: 크기 조정, 노이즈 제거
2. **색상 변환**: RGB → Grayscale
3. **대비 향상**: 히스토그램 스트레칭
4. **엣지 검출**: Sobel, Canny 필터
5. **후처리**: 형태학적 연산

---

## 2. 과제이론 (20분)

### 프로젝트 구조 확장

```
Project1MyScanner/
├── CameraActivity.kt      ← ImageAnalysis 추가
├── DocumentAnalyzer.kt    ← NEW: 실시간 분석기
├── DocumentProcessor.kt   ← NEW: 이미지 처리 유틸
├── MainActivity.kt
└── fragment/
    └── HomeFragment.kt
```

### 1단계: DocumentAnalyzer 구현

```kotlin
class DocumentAnalyzer(
    private val onImageProcessed: (Bitmap?) -> Unit,
    private val isEdgeDetectionEnabled: () -> Boolean = { false }
) : ImageAnalysis.Analyzer {
    
    companion object {
        private const val PROCESS_INTERVAL = 15 // 15프레임마다 처리
    }
    
    private var frameCount = 0
    
    override fun analyze(image: ImageProxy) {
        frameCount++
        
        // 성능 최적화: 15프레임마다만 처리
        if (frameCount % PROCESS_INTERVAL == 0) {
            try {
                // ImageProxy → Bitmap 변환
                val bitmap = DocumentProcessor.imageProxyToBitmap(image)
                
                if (bitmap != null) {
                    // 크기 축소 (480px 기준)
                    val resized = DocumentProcessor.resizeForProcessing(bitmap, 480)
                    
                    // 문서 처리 적용
                    val processed = DocumentProcessor.processForScan(
                        resized, isEdgeDetectionEnabled()
                    )
                    
                    // UI 업데이트 콜백
                    onImageProcessed(processed)
                    
                    // 메모리 해제
                    if (bitmap != resized) {
                        bitmap.recycle()
                    }
                }
            } catch (e: Exception) {
                Log.e(TAG, "이미지 처리 오류", e)
            }
        }
        
        // 필수: 이미지 프록시 해제
        image.close()
    }
}
```

### 2단계: YUV → Bitmap 변환

```kotlin
// DocumentProcessor.kt 핵심 함수
fun imageProxyToBitmap(image: ImageProxy): Bitmap? {
    return if (image.format == ImageFormat.YUV_420_888) {
        yuv420ToBitmap(image)
    } else {
        null
    }
}

private fun yuv420ToBitmap(image: ImageProxy): Bitmap? {
    // Y, U, V 채널 버퍼 가져오기
    val yBuffer = image.planes[0].buffer
    val uBuffer = image.planes[1].buffer
    val vBuffer = image.planes[2].buffer
    
    val ySize = yBuffer.remaining()
    val uSize = uBuffer.remaining()
    val vSize = vBuffer.remaining()
    
    // NV21 형식으로 변환
    val nv21 = ByteArray(ySize + uSize + vSize)
    
    // Y 채널 복사
    yBuffer.get(nv21, 0, ySize)
    
    // U, V 채널 인터리빙
    val uvPixelStride = image.planes[1].pixelStride
    if (uvPixelStride == 1) {
        uBuffer.get(nv21, ySize, uSize)
        vBuffer.get(nv21, ySize + uSize, vSize)
    } else {
        var pos = ySize
        for (i in 0 until uSize / uvPixelStride) {
            nv21[pos] = vBuffer.get(i * uvPixelStride)
            nv21[pos + 1] = uBuffer.get(i * uvPixelStride)
            pos += 2
        }
    }
    
    // YuvImage → JPEG → Bitmap
    val yuvImage = YuvImage(nv21, ImageFormat.NV21, image.width, image.height, null)
    val out = ByteArrayOutputStream()
    yuvImage.compressToJpeg(Rect(0, 0, image.width, image.height), 100, out)
    val imageBytes = out.toByteArray()
    
    return BitmapFactory.decodeByteArray(imageBytes, 0, imageBytes.size)
}
```

### 3단계: 그레이스케일 변환

```kotlin
fun toGrayscale(bitmap: Bitmap): Bitmap {
    val width = bitmap.width
    val height = bitmap.height
    val result = Bitmap.createBitmap(width, height, Bitmap.Config.ARGB_8888)
    
    val canvas = Canvas(result)
    val paint = Paint()
    
    // ColorMatrix로 채도 0 설정
    val colorMatrix = ColorMatrix().apply {
        setSaturation(0f)  // 0 = 흑백, 1 = 원본 색상
    }
    paint.colorFilter = ColorMatrixColorFilter(colorMatrix)
    
    canvas.drawBitmap(bitmap, 0f, 0f, paint)
    
    return result
}
```

### 4단계: 대비 향상 (히스토그램 스트레칭)

```kotlin
fun enhanceContrast(bitmap: Bitmap, factor: Float = 1.5f): Bitmap {
    val width = bitmap.width
    val height = bitmap.height
    val result = Bitmap.createBitmap(width, height, Bitmap.Config.ARGB_8888)
    
    val canvas = Canvas(result)
    val paint = Paint()
    
    val colorMatrix = ColorMatrix().apply {
        // RGB 채널 스케일링
        setScale(factor, factor, factor, 1f)
        
        // 밝기 오프셋 계산
        val brightness = -0.5f * factor + 0.5f
        val array = this.array
        array[4] = brightness * 255   // R 채널 오프셋
        array[9] = brightness * 255   // G 채널 오프셋
        array[14] = brightness * 255  // B 채널 오프셋
    }
    
    paint.colorFilter = ColorMatrixColorFilter(colorMatrix)
    canvas.drawBitmap(bitmap, 0f, 0f, paint)
    
    return result
}
```

### 5단계: Sobel 엣지 검출

```kotlin
fun detectEdges(bitmap: Bitmap): Bitmap {
    val width = bitmap.width
    val height = bitmap.height
    val result = Bitmap.createBitmap(width, height, Bitmap.Config.ARGB_8888)
    
    // 픽셀 배열 추출
    val pixels = IntArray(width * height)
    bitmap.getPixels(pixels, 0, width, 0, 0, width, height)
    
    val newPixels = IntArray(width * height)
    
    // Sobel 필터 적용 (3x3 커널)
    for (y in 1 until height - 1) {
        for (x in 1 until width - 1) {
            val idx = y * width + x
            
            // 3x3 윈도우의 픽셀 밝기값 추출
            val tl = pixels[(y - 1) * width + (x - 1)] and 0xFF  // 좌상
            val tm = pixels[(y - 1) * width + x] and 0xFF        // 상
            val tr = pixels[(y - 1) * width + (x + 1)] and 0xFF  // 우상
            val ml = pixels[y * width + (x - 1)] and 0xFF        // 좌
            val mm = pixels[y * width + x] and 0xFF              // 중앙
            val mr = pixels[y * width + (x + 1)] and 0xFF        // 우
            val bl = pixels[(y + 1) * width + (x - 1)] and 0xFF  // 좌하
            val bm = pixels[(y + 1) * width + x] and 0xFF        // 하
            val br = pixels[(y + 1) * width + (x + 1)] and 0xFF  // 우하
            
            // 수평/수직 그래디언트 계산
            val gx = (tr + 2 * mr + br) - (tl + 2 * ml + bl)  // 수평 Sobel
            val gy = (bl + 2 * bm + br) - (tl + 2 * tm + tr)  // 수직 Sobel
            
            // 그래디언트 크기 계산
            var magnitude = kotlin.math.sqrt((gx * gx + gy * gy).toDouble()).toInt()
            magnitude = magnitude.coerceIn(0, 255)
            
            // 엣지를 검은색으로 표시
            val edgeValue = 255 - magnitude
            
            // ARGB 값 설정
            newPixels[idx] = (0xFF shl 24) or (edgeValue shl 16) or 
                           (edgeValue shl 8) or edgeValue
        }
    }
    
    result.setPixels(newPixels, 0, width, 0, 0, width, height)
    return result
}
```

### 6단계: CameraActivity 통합

```kotlin
class CameraActivity : AppCompatActivity() {
    private var imageAnalyzer: ImageAnalysis? = null
    private var isScanModeEnabled = false
    private var isEdgeDetectionEnabled = false
    
    private fun startCamera() {
        // ... 기존 Preview, ImageCapture 설정
        
        // ImageAnalysis 설정
        imageAnalyzer = ImageAnalysis.Builder()
            .setTargetRotation(windowManager.defaultDisplay.rotation)
            .setBackpressureStrategy(ImageAnalysis.STRATEGY_KEEP_ONLY_LATEST)
            .build()
            .also {
                it.setAnalyzer(cameraExecutor, DocumentAnalyzer(
                    onImageProcessed = { processedBitmap ->
                        // UI 스레드에서 이미지 업데이트
                        runOnUiThread {
                            if (isScanModeEnabled && processedBitmap != null) {
                                binding.processedImageView.setImageBitmap(processedBitmap)
                            }
                        }
                    },
                    isEdgeDetectionEnabled = { isEdgeDetectionEnabled }
                ))
            }
        
        // 세 개 Use Case 모두 바인딩
        camera = cameraProvider.bindToLifecycle(
            this, cameraSelector, preview, imageCapture, imageAnalyzer
        )
    }
    
    // 길게 누르기로 모드 전환
    private fun toggleScanMode() {
        isScanModeEnabled = !isScanModeEnabled
        
        if (isScanModeEnabled) {
            binding.processedImageView.visibility = View.VISIBLE
            Toast.makeText(this, "스캔 모드 활성화", Toast.LENGTH_SHORT).show()
        } else {
            binding.processedImageView.visibility = View.GONE
            binding.processedImageView.setImageBitmap(null)
            Toast.makeText(this, "스캔 모드 비활성화", Toast.LENGTH_SHORT).show()
        }
    }
    
    private fun toggleEdgeDetection() {
        isEdgeDetectionEnabled = !isEdgeDetectionEnabled
        
        val message = if (isEdgeDetectionEnabled) {
            "엣지 검출 모드 활성화"
        } else {
            "일반 스캔 모드"
        }
        Toast.makeText(this, message, Toast.LENGTH_SHORT).show()
    }
}
```

---

## 3. 과제피드백 (20분)

### 자주 발생하는 성능 문제

#### 1. 메모리 부족 (OutOfMemoryError)
```kotlin
// 문제: 모든 프레임 처리
override fun analyze(image: ImageProxy) {
    val bitmap = imageProxyToBitmap(image)  // 매번 큰 메모리 할당
    processImage(bitmap)
    image.close()
}

// 해결: 프레임 스킵 + 크기 조정
override fun analyze(image: ImageProxy) {
    frameCount++
    if (frameCount % PROCESS_INTERVAL == 0) {  // 15프레임마다만 처리
        val bitmap = imageProxyToBitmap(image)
        val resized = resizeForProcessing(bitmap, 480)  // 크기 축소
        processImage(resized)
        bitmap?.recycle()  // 메모리 해제
    }
    image.close()
}
```

#### 2. UI 스레드 블록킹
```kotlin
// 문제: UI 스레드에서 직접 처리
it.setAnalyzer(ContextCompat.getMainExecutor(this), analyzer)

// 해결: 백그라운드 스레드 사용
it.setAnalyzer(cameraExecutor, analyzer)

// UI 업데이트는 runOnUiThread 사용
runOnUiThread {
    binding.processedImageView.setImageBitmap(processedBitmap)
}
```

#### 3. ImageProxy 미해제
```kotlin
// 문제: close() 호출 누락
override fun analyze(image: ImageProxy) {
    processImage(image)
    // image.close() 누락 → 메모리 리크
}

// 해결: try-finally 또는 확실한 close() 호출
override fun analyze(image: ImageProxy) {
    try {
        processImage(image)
    } finally {
        image.close()  // 반드시 호출
    }
}
```

#### 4. 비트맵 재활용 문제
```kotlin
// 문제: 재활용된 비트맵 사용
val bitmap = createBitmap(...)
bitmap.recycle()
canvas.drawBitmap(bitmap, ..., paint)  // 크래시 발생

// 해결: 재활용 상태 확인
if (!bitmap.isRecycled) {
    canvas.drawBitmap(bitmap, 0f, 0f, paint)
}
```

### 성능 최적화 전략

#### 1. 적응적 품질 조정
```kotlin
class AdaptiveProcessor {
    private var currentQuality = QUALITY_HIGH
    private var lastProcessTime = 0L
    
    fun processFrame(bitmap: Bitmap): Bitmap {
        val startTime = System.currentTimeMillis()
        
        val result = when (currentQuality) {
            QUALITY_HIGH -> processHighQuality(bitmap)
            QUALITY_MEDIUM -> processMediumQuality(bitmap)
            QUALITY_LOW -> processLowQuality(bitmap)
        }
        
        val processTime = System.currentTimeMillis() - startTime
        adjustQuality(processTime)
        
        return result
    }
    
    private fun adjustQuality(processTime: Long) {
        when {
            processTime > 100 && currentQuality > QUALITY_LOW -> {
                currentQuality--  // 품질 낮추기
            }
            processTime < 50 && currentQuality < QUALITY_HIGH -> {
                currentQuality++  // 품질 높이기
            }
        }
    }
}
```

#### 2. 메모리 풀 활용
```kotlin
object BitmapPool {
    private val pool = mutableListOf<Bitmap>()
    
    fun getBitmap(width: Int, height: Int): Bitmap {
        val reusable = pool.find { 
            !it.isRecycled && it.width >= width && it.height >= height 
        }
        
        return if (reusable != null) {
            pool.remove(reusable)
            reusable
        } else {
            Bitmap.createBitmap(width, height, Bitmap.Config.ARGB_8888)
        }
    }
    
    fun returnBitmap(bitmap: Bitmap) {
        if (!bitmap.isRecycled && pool.size < MAX_POOL_SIZE) {
            pool.add(bitmap)
        }
    }
}
```

#### 3. 백그라운드 스레드 관리
```kotlin
class CameraActivity : AppCompatActivity() {
    private val cameraExecutor = Executors.newSingleThreadExecutor()
    private val processingExecutor = Executors.newFixedThreadPool(2)
    
    override fun onDestroy() {
        super.onDestroy()
        
        // 스레드 정리
        cameraExecutor.shutdown()
        processingExecutor.shutdown()
        
        try {
            if (!cameraExecutor.awaitTermination(800, TimeUnit.MILLISECONDS)) {
                cameraExecutor.shutdownNow()
            }
            if (!processingExecutor.awaitTermination(800, TimeUnit.MILLISECONDS)) {
                processingExecutor.shutdownNow()
            }
        } catch (e: InterruptedException) {
            cameraExecutor.shutdownNow()
            processingExecutor.shutdownNow()
        }
    }
}
```

---

## 4. Q&A (10분)

### Q1: 실시간 처리가 너무 느린데 어떻게 최적화하나요?
```kotlin
// 1단계: 처리 간격 늘리기
private const val PROCESS_INTERVAL = 30  // 15 → 30으로 변경

// 2단계: 이미지 크기 더 줄이기
val resized = resizeForProcessing(bitmap, 320)  // 480 → 320

// 3단계: 간단한 알고리즘 사용
fun processForScan(bitmap: Bitmap, fastMode: Boolean = true): Bitmap {
    return if (fastMode) {
        // 단순 그레이스케일 + 대비만
        enhanceContrast(toGrayscale(bitmap), 2.0f)
    } else {
        // 전체 처리 파이프라인
        enhanceDocumentEdges(bitmap)
    }
}
```

### Q2: 여러 이미지 처리 모드를 어떻게 구현하나요?
```kotlin
enum class ProcessingMode {
    NORMAL,      // 일반 스캔
    EDGE_DETECT, // 엣지 검출
    HIGH_CONTRAST, // 고대비
    BLACK_WHITE  // 순수 흑백
}

fun processForScan(bitmap: Bitmap, mode: ProcessingMode): Bitmap {
    val grayscale = toGrayscale(bitmap)
    
    return when (mode) {
        ProcessingMode.NORMAL -> enhanceContrast(grayscale, 1.5f)
        ProcessingMode.EDGE_DETECT -> detectEdges(grayscale)
        ProcessingMode.HIGH_CONTRAST -> enhanceContrast(grayscale, 2.5f)
        ProcessingMode.BLACK_WHITE -> thresholdBinary(grayscale, 128)
    }
}
```

### Q3: ML Kit과 연동하여 텍스트 인식도 가능한가요?
```kotlin
// ML Kit Text Recognition 추가
private val textRecognizer = TextRecognition.getClient(
    TextRecognizerOptions.DEFAULT_OPTIONS
)

override fun analyze(image: ImageProxy) {
    val mediaImage = image.image
    if (mediaImage != null) {
        val inputImage = InputImage.fromMediaImage(
            mediaImage, image.imageInfo.rotationDegrees
        )
        
        textRecognizer.process(inputImage)
            .addOnSuccessListener { visionText ->
                // 인식된 텍스트 처리
                for (block in visionText.textBlocks) {
                    Log.d(TAG, "인식된 텍스트: ${block.text}")
                }
            }
            .addOnFailureListener { e ->
                Log.e(TAG, "텍스트 인식 실패", e)
            }
            .addOnCompleteListener {
                image.close()
            }
    }
}
```

### Q4: 배터리 사용량을 줄이려면?
```kotlin
class BatteryAwareAnalyzer : ImageAnalysis.Analyzer {
    private var isLowPowerMode = false
    
    override fun analyze(image: ImageProxy) {
        // 배터리 상태 확인
        val batteryLevel = getBatteryLevel()
        isLowPowerMode = batteryLevel < 20
        
        val interval = if (isLowPowerMode) {
            PROCESS_INTERVAL * 3  // 절전 모드에서 3배 느리게
        } else {
            PROCESS_INTERVAL
        }
        
        if (frameCount % interval == 0) {
            // 처리 로직
        }
        
        image.close()
    }
}
```

---

## 핵심 개념 정리

### 새로 배운 기술
- **ImageAnalysis API**: 실시간 프레임 분석
- **YUV 색상 변환**: CameraX의 기본 이미지 형식 처리
- **Sobel 엣지 검출**: 컴퓨터 비전 필터링
- **ColorMatrix**: 이미지 색상 변환
- **메모리 관리**: 비트맵 재활용, 메모리 풀

### 5주차와 6주차 비교

| 구분 | 5주차 (ImageCapture) | 6주차 (ImageAnalysis) |
|------|---------------------|----------------------|
| 처리 방식 | 일회성 촬영 | 연속적 실시간 분석 |
| 메모리 사용 | 순간적 대량 사용 | 지속적 최적화 필요 |
| 성능 고려사항 | 품질 우선 | 속도와 효율성 우선 |
| 주요 기술 | EXIF, MediaStore | YUV 변환, 이미지 필터 |
| 사용 사례 | 문서 저장 | 실시간 스캔 미리보기 |

### 실무 적용 포인트
- **QR/바코드 스캐너**: MLKit Barcode API 연동
- **실시간 번역**: MLKit Translation API
- **증강현실**: ARCore와 ImageAnalysis 결합
- **얼굴 인식**: MLKit Face Detection
- **문서 자동 촬영**: 엣지 검출로 문서 경계 인식