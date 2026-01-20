# Health Plugin

Flutter Plugin 用於整合工研院健康計算 SDK (ITRIHRBR)，支援藍牙健康裝置數據解析。

## 特色功能

- ✅ 支援 Android 和 iOS 雙平台
- ✅ 多裝置同時管理（每個裝置獨立 SDK 實例）
- ✅ 線程安全設計（可在背景 isolate 使用）
- ✅ 支援 ForegroundTask 背景服務
- ✅ 延遲初始化，節省記憶體

## 支援的健康數據

| 數據欄位 | 類型 | 說明 |
|---------|------|------|
| HRValue | int | 心率（bpm） |
| BRValue | int | 呼吸率（bpm） |
| TempValue | double | 體溫（°C） |
| PowerValue | int | 電量（%） |
| IsWearing | bool | 是否佩戴 |
| StepValue | int | 步數 |
| GyroValueX/Y/Z | int | 陀螺儀數值 |
| HRFiltered | List\<double\> | 心率濾波數據 |
| BRFiltered | List\<double\> | 呼吸濾波數據 |
| RawData | List\<int\> | 原始數據 |
| FFTOut | List\<double\> | FFT 輸出 |

---

# 📦 安裝與設定

## 前置準備

- Flutter SDK >= 3.3.0
- iOS 部署目標 >= 13.0
- Android minSdkVersion >= 21

### 必要的 SDK 檔案

- **Android**: `itriHRBR_new.jar`
- **iOS**: `ITRIHRBR.framework`

---

# 🤖 Android 平台設定

## 步驟 1：放置 SDK 檔案

將 JAR 檔案放到以下位置：

```
android/app/libs/itriHRBR_new.jar
```

## 步驟 2：修改 build.gradle

編輯 `android/app/build.gradle`，確保有以下設定：

```gradle
android {
    // ... 其他設定
}

dependencies {
    // ✅ 讀取 libs 目錄下的所有 JAR 檔
    implementation fileTree(dir: 'libs', include: ['*.jar'])

    // ... 其他依賴
}
```

## 步驟 3：建立 SdkManager.kt

在 `android/app/src/main/kotlin/com/example/<你的專案名>/SdkManager.kt` 建立檔案：

```kotlin
package com.example.foreground_demo_pjo  // ✅ 改成你的 package name

import com.itri.multible.itriuwbhr32hz.HealthCalculate

/**
 * 全局 SDK 管理器
 * - 使用 object 單例確保主執行緒和背景執行緒共用
 * - 每個設備有獨立的 SDK 實例和鎖
 */
object SdkManager {

    private val healthCalculators = mutableMapOf<String, HealthCalculate>()
    private val sdkLocks = mutableMapOf<String, Any>()

    /**
     * 取得或建立 SDK 實例（延遲初始化）
     */
    @JvmStatic
    fun getOrCreateCalculator(deviceId: String, type: Int = 3): HealthCalculate {
        synchronized(healthCalculators) {
            return healthCalculators.getOrPut(deviceId) {
                println("[SdkManager] 🆕 為設備 $deviceId 建立新的 HealthCalculate 實例 (type=$type)")
                HealthCalculate(type)
            }
        }
    }

    /**
     * 取得設備專用的鎖（確保同一設備的處理是同步的）
     */
    @JvmStatic
    fun getSdkLock(deviceId: String): Any {
        synchronized(sdkLocks) {
            return sdkLocks.getOrPut(deviceId) { Any() }
        }
    }

    /**
     * 處理藍牙數據包
     */
    @JvmStatic
    fun processSplitPackage(
        deviceId: String,
        data: ByteArray,
        type: Int = 3
    ): HashMap<String, Any> {
        // 參數驗證
        if (data.isEmpty()) {
            throw IllegalArgumentException("Received empty data array")
        }

        if (data.size < 17) {
            throw IllegalArgumentException(
                "Data length ${data.size} is less than required 17 bytes"
            )
        }

        val lock = getSdkLock(deviceId)
        val calculator = getOrCreateCalculator(deviceId, type)

        val startTime = System.currentTimeMillis()

        // ✅ 同步執行 splitPackage
        val splitResult: Int = synchronized(lock) {
            calculator.splitPackage(data)
        }

        val elapsedTime = System.currentTimeMillis() - startTime

        // 收集所有健康數據
        val healthData = HashMap<String, Any>()
        healthData["deviceId"] = deviceId
        healthData["processingTime"] = elapsedTime
        healthData["splitResult"] = splitResult

        healthData["BRFiltered"] = calculator.getBRFiltered().map { it.toDouble() }
        healthData["BRValue"] = calculator.getBRValue()
        healthData["FFTOut"] = calculator.getFFTOut().map { it.toDouble() }
        healthData["GyroValueX"] = calculator.getGyroValueX()
        healthData["GyroValueY"] = calculator.getGyroValueY()
        healthData["GyroValueZ"] = calculator.getGyroValueZ()
        healthData["HRFiltered"] = calculator.getHRFiltered().map { it.toDouble() }
        healthData["HRValue"] = calculator.getHRValue()
        healthData["HumValue"] = calculator.getHumValue()
        healthData["IsWearing"] = calculator.getIsWearing()
        healthData["PetPoseValue"] = calculator.getPetPoseValue()
        healthData["PowerValue"] = calculator.getPowerValue()
        healthData["RawData"] = calculator.getRawData().map { it.toInt() }
        healthData["StepValue"] = calculator.getStepValue()
        healthData["TempValue"] = calculator.getTempValue()
        healthData["TimeStamp"] = calculator.getTimeStamp()
        healthData["Type"] = calculator.getType()

        println("[SdkManager] ✅ 設備 $deviceId 處理完成 (${elapsedTime}ms)")

        return healthData
    }

    /**
     * 清理特定設備
     */
    @JvmStatic
    fun disposeDevice(deviceId: String) {
        synchronized(healthCalculators) {
            healthCalculators.remove(deviceId)
            println("[SdkManager] 🗑️ 已清理設備 $deviceId")
        }
        synchronized(sdkLocks) {
            sdkLocks.remove(deviceId)
        }
    }

    /**
     * 清理所有設備
     */
    @JvmStatic
    fun disposeAll() {
        synchronized(healthCalculators) {
            healthCalculators.clear()
            println("[SdkManager] 🗑️ 已清理所有實例")
        }
        synchronized(sdkLocks) {
            sdkLocks.clear()
        }
    }

    /**
     * 取得狀態資訊
     */
    @JvmStatic
    fun getStatus(deviceId: String? = null): HashMap<String, Any> {
        val status = HashMap<String, Any>()

        synchronized(healthCalculators) {
            if (deviceId != null) {
                status["hasInstance"] = healthCalculators.containsKey(deviceId)
                status["deviceId"] = deviceId
            } else {
                status["totalInstances"] = healthCalculators.size
                status["deviceIds"] = healthCalculators.keys.toList()
            }
        }

        return status
    }
}
```

## 步驟 4：建立 HealthCalculatePlugin.kt

在 `android/app/src/main/kotlin/com/example/<你的專案名>/HealthCalculatePlugin.kt` 建立檔案：

```kotlin
package com.example.foreground_demo_pjo  // ✅ 改成你的 package name

import io.flutter.embedding.engine.plugins.FlutterPlugin
import io.flutter.plugin.common.MethodChannel

/**
 * Flutter Plugin - 負責轉發呼叫到 SdkManager
 */
class HealthCalculatePlugin : FlutterPlugin {

    companion object {
        private const val CHANNEL = "com.example.foreground_demo_pjo/health_calculate"  // ✅ 改成你的 channel name
    }

    private var channel: MethodChannel? = null

    override fun onAttachedToEngine(binding: FlutterPlugin.FlutterPluginBinding) {
        val engineId = System.identityHashCode(binding.flutterEngine)
        val threadName = Thread.currentThread().name

        println("[HealthCalculatePlugin] ⭐ Plugin 附加到引擎 #$engineId")
        println("[HealthCalculatePlugin] 🧵 執行緒: $threadName")

        channel = MethodChannel(binding.binaryMessenger, CHANNEL)
        channel?.setMethodCallHandler { call, result ->
            handleMethodCall(call, result)
        }

        println("[HealthCalculatePlugin] ✅ MethodChannel 已註冊完成")
    }

    override fun onDetachedFromEngine(binding: FlutterPlugin.FlutterPluginBinding) {
        println("[HealthCalculatePlugin] 🛑 Plugin 從引擎分離")

        channel?.setMethodCallHandler(null)
        channel = null
    }

    private fun handleMethodCall(
        call: io.flutter.plugin.common.MethodCall,
        result: io.flutter.plugin.common.MethodChannel.Result
    ) {
        val threadName = Thread.currentThread().name
        println("[HealthCalculatePlugin] ⭐ 收到方法呼叫: ${call.method} (執行緒: $threadName)")

        try {
            when (call.method) {
                "initialize" -> {
                    val type: Int? = call.argument("type")
                    if (type != null) {
                        println("[HealthCalculatePlugin] ✅ Initialize with type: $type")
                        result.success(null)
                    } else {
                        result.error("INVALID_ARGUMENT", "Type is required.", null)
                    }
                }

                "splitPackage" -> {
                    val data = call.argument<ByteArray>("data")
                    val deviceId = call.argument<String>("deviceId")

                    if (data == null) {
                        result.error("INVALID_ARGUMENT", "Data is required.", null)
                        return
                    }

                    if (deviceId == null) {
                        result.error("INVALID_ARGUMENT", "DeviceId is required.", null)
                        return
                    }

                    // ✅ 呼叫 SdkManager 處理
                    val healthData = SdkManager.processSplitPackage(deviceId, data)
                    result.success(healthData)
                }

                "getStatus" -> {
                    val deviceId: String? = call.argument("deviceId")
                    val status = SdkManager.getStatus(deviceId)
                    result.success(status)
                }

                "dispose" -> {
                    val deviceId: String? = call.argument("deviceId")

                    if (deviceId != null) {
                        SdkManager.disposeDevice(deviceId)
                    } else {
                        SdkManager.disposeAll()
                    }

                    result.success(null)
                }

                else -> {
                    println("[HealthCalculatePlugin] ❌ 未知方法: ${call.method}")
                    result.notImplemented()
                }
            }
        } catch (e: Exception) {
            println("[HealthCalculatePlugin] ❌ 錯誤: ${e.message}")
            e.printStackTrace()
            result.error("SDK_ERROR", e.message, null)
        }
    }
}
```

## 步驟 5：在 MainActivity 註冊 Plugin

編輯 `android/app/src/main/kotlin/com/example/<你的專案名>/MainActivity.kt`：

```kotlin
package com.example.foreground_demo_pjo  // ✅ 你的 package name

import io.flutter.embedding.android.FlutterActivity
import io.flutter.embedding.engine.FlutterEngine

class MainActivity: FlutterActivity() {
    override fun configureFlutterEngine(flutterEngine: FlutterEngine) {
        super.configureFlutterEngine(flutterEngine)

        // ✅ 註冊 HealthCalculatePlugin
        flutterEngine.plugins.add(HealthCalculatePlugin())
    }
}
```

## 步驟 6：確認權限（如果使用藍牙）

編輯 `android/app/src/main/AndroidManifest.xml`：

```xml
<manifest>
    <!-- 藍牙權限 (Android 12+) -->
    <uses-permission android:name="android.permission.BLUETOOTH_SCAN" />
    <uses-permission android:name="android.permission.BLUETOOTH_CONNECT" />

    <!-- 位置權限（藍牙掃描需要） -->
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />

    <application>
        <!-- ... -->
    </application>
</manifest>
```

---

# 🍎 iOS 平台設定

## 步驟 1：放置 SDK Framework

將 Framework 放到以下位置：

```
ios/libs/ITRIHRBR.framework
```

## 步驟 2：在 Xcode 中加入 Framework

**重要：這是 iOS 最容易出錯的步驟！**

1. 打開 Xcode workspace：
   ```bash
   open ios/Runner.xcworkspace
   ```

2. 在左側專案導航中，點選最上層的 `Runner` 專案

3. 選擇 `TARGETS` → `Runner`

4. 切換到 `General` Tab

5. 找到 `Frameworks, Libraries, and Embedded Content` 區塊

6. 點選 `+` 按鈕

7. 點選 `Add Other...` → `Add Files...`

8. 瀏覽到 `ios/libs/ITRIHRBR.framework` 並選擇

9. **關鍵步驟**：確保右側的設定是 `Embed & Sign`

   ```
   ITRIHRBR.framework    ✅ Embed & Sign
   ```

## 步驟 3：建立 HealthCalculatePlugin.swift

**在 Xcode 中建立檔案**：

1. 右鍵點擊左側的 `Runner` 資料夾
2. 選擇 `New File...`
3. 選擇 `Swift File`
4. 命名為 `HealthCalculatePlugin.swift`
5. 確認加入到 `Runner` Target

**檔案內容**：

```swift
import Foundation
import Flutter
import UIKit
import ITRIHRBR  // ✅ 引入工研院 SDK

public class HealthCalculatePlugin: NSObject, FlutterPlugin {

    // 多裝置管理
    private var healthCalculators: [String: HRBRCalculate] = [:]
    private var defaultType: Int = 3
    private var processingFlags: [String: Bool] = [:]
    private let lock = NSLock()

    // ✅ 註冊 Method Channel
    public static func register(with registrar: FlutterPluginRegistrar) {
        let channel = FlutterMethodChannel(
            name: "com.example.foreground_demo_pjo/health_calculate",  // ✅ 改成你的 channel name
            binaryMessenger: registrar.messenger()
        )
        let instance = HealthCalculatePlugin()
        registrar.addMethodCallDelegate(instance, channel: channel)
    }

    // ✅ 處理 Flutter 呼叫
    public func handle(_ call: FlutterMethodCall, result: @escaping FlutterResult) {
        switch call.method {

        // 初始化（只記住類型）
        case "initialize":
            guard let args = call.arguments as? [String: Any],
                  let type = args["type"] as? Int else {
                result(FlutterError(
                    code: "INVALID_ARGUMENT",
                    message: "Required argument: 'type' (Int)",
                    details: nil
                ))
                return
            }

            defaultType = type
            print("✅ [iOS] Default SDK type set to \(type)")
            result("Default type set to \(type)")

        // 解析藍牙數據（延遲初始化）
        case "splitPackage":
            guard let args = call.arguments as? [String: Any],
                  let data = args["data"] as? FlutterStandardTypedData,
                  let deviceId = args["deviceId"] as? String else {
                result(FlutterError(
                    code: "INVALID_ARGUMENT",
                    message: "Required arguments: 'data' (ByteArray) and 'deviceId' (String)",
                    details: nil
                ))
                return
            }

            let byteArray: [UInt8] = [UInt8](data.data)

            // 驗證數據長度
            if byteArray.isEmpty {
                result(FlutterError(
                    code: "EMPTY_DATA",
                    message: "Received empty data array",
                    details: nil
                ))
                return
            }

            if byteArray.count < 17 {
                result(FlutterError(
                    code: "INSUFFICIENT_DATA",
                    message: "Data length \(byteArray.count) is less than required 17 bytes",
                    details: nil
                ))
                return
            }

            // ✅ 延遲初始化（首次使用才建立）
            lock.lock()

            if healthCalculators[deviceId] == nil {
                let calculator = HRBRCalculate(index: defaultType)
                healthCalculators[deviceId] = calculator
                print("🆕 [iOS] Created SDK instance for device \(deviceId) with type \(defaultType)")
            }

            guard let calculator = healthCalculators[deviceId] else {
                lock.unlock()
                result(FlutterError(
                    code: "INIT_ERROR",
                    message: "Failed to create SDK instance",
                    details: nil
                ))
                return
            }

            lock.unlock()

            // ✅ 呼叫 SDK 處理數據
            let startTime = Date()
            let splitResult = calculator.splitPackage(data: byteArray)
            let elapsedTime = Date().timeIntervalSince(startTime) * 1000

            print("[iOS SDK] 設備 \(deviceId) 處理耗時: \(String(format: "%.2f", elapsedTime))ms, 結果碼: \(splitResult)")

            // 判斷結果碼
            switch splitResult {
            case -1:
                print("[iOS SDK] ✅ 資料解析成功")
            case 101:
                print("[iOS SDK] ⚠️ ERROR_FIRST_BYTE: data[0] != 0xFF")
            case 102:
                print("[iOS SDK] ⚠️ ERROR_CHECKSUM: 校驗碼不正確")
            default:
                print("[iOS SDK] ⚠️ 未知結果碼: \(splitResult)")
            }

            // ✅ 封裝健康數據並回傳
            let healthData = calculator.hrbrData
            let returnData: [String: Any?] = [
                "deviceId": deviceId,
                "BRValue": healthData.BRValue,
                "HRValue": healthData.HRValue,
                "HumValue": healthData.HumValue,
                "IsWearing": healthData.isWearing,
                "PetPoseValue": healthData.PetPose,
                "PowerValue": healthData.PowerValue,
                "StepValue": healthData.StepValue,
                "TempValue": healthData.TempValue,
                "TimeStamp": healthData.TimeStamp,
                "GyroValueX": healthData.GyroValueX,
                "GyroValueY": healthData.GyroValueY,
                "GyroValueZ": healthData.GyroValueZ,
                "RRIValue": healthData.RRIValue,
                "BRFiltered": healthData.m_DrawBRRawdata,
                "FFTOut": healthData.fft_array,
                "HRFiltered": healthData.m_DrawHRRawdata,
                "RawData": healthData.m_HRdoubleRawdata.map { Int($0) }
            ]

            result(returnData)

        // 清理設備
        case "dispose":
            lock.lock()
            defer { lock.unlock() }

            if let args = call.arguments as? [String: Any],
               let deviceId = args["deviceId"] as? String {
                if healthCalculators.removeValue(forKey: deviceId) != nil {
                    print("🗑️ [iOS] 已清理設備 \(deviceId)")
                }
                processingFlags.removeValue(forKey: deviceId)
                result("Disposed device \(deviceId)")
            } else {
                let deviceCount = healthCalculators.count
                healthCalculators.removeAll()
                processingFlags.removeAll()
                print("🗑️ [iOS] 已清理所有 \(deviceCount) 個實例")
                result("Disposed all \(deviceCount) devices")
            }

        // 取得狀態
        case "getStatus":
            lock.lock()
            defer { lock.unlock() }

            var status: [String: Any] = [:]

            if let args = call.arguments as? [String: Any],
               let deviceId = args["deviceId"] as? String {
                status["hasInstance"] = healthCalculators[deviceId] != nil
                status["deviceId"] = deviceId
                status["isProcessing"] = processingFlags[deviceId] ?? false
            } else {
                status["totalInstances"] = healthCalculators.count
                status["deviceIds"] = Array(healthCalculators.keys)
                status["processingDevices"] = processingFlags.filter { $0.value }.map { $0.key }
            }

            result(status)

        default:
            result(FlutterMethodNotImplemented)
        }
    }
}
```

## 步驟 4：在 AppDelegate.swift 註冊 Plugin

編輯 `ios/Runner/AppDelegate.swift`：

```swift
import UIKit
import Flutter

@UIApplicationMain
@objc class AppDelegate: FlutterAppDelegate {
  override func application(
    _ application: UIApplication,
    didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?
  ) -> Bool {
    GeneratedPluginRegistrant.register(with: self)

    // ✅ 如果有使用 ForegroundTask，加上這行
    FlutterForegroundTaskPlugin.setPluginRegistrantCallback(registerPlugins)

    return super.application(application, didFinishLaunchingWithOptions: launchOptions)
  }
}

// ✅ 註冊自訂 Plugin（非常重要！）
func registerPlugins(registry: FlutterPluginRegistry) {
  GeneratedPluginRegistrant.register(with: registry)

  // ✅ 註冊 HealthCalculatePlugin
  if let registrar = registry.registrar(forPlugin: "HealthCalculatePlugin") {
    HealthCalculatePlugin.register(with: registrar)
  }
}
```

**注意**：如果沒有使用 ForegroundTask，也要確保 `registerPlugins` 函數被呼叫，否則背景服務無法使用 Plugin。

## 步驟 5：修改 Podfile

編輯 `ios/Podfile`：

```ruby
platform :ios, '13.0'  # ✅ 確保最低版本

target 'Runner' do
  use_frameworks!
  use_modular_headers!

  flutter_install_all_ios_pods File.dirname(File.realpath(__FILE__))
end
```

## 步驟 6：執行 Pod Install

```bash
cd ios
pod install
cd ..
```

## 步驟 7：確認權限（如果使用藍牙）

編輯 `ios/Runner/Info.plist`：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <!-- ... 其他設定 ... -->

    <!-- ✅ 藍牙權限 -->
    <key>NSBluetoothAlwaysUsageDescription</key>
    <string>需要使用藍牙連接健康監測裝置</string>

    <!-- ✅ 位置權限（藍牙掃描需要） -->
    <key>NSLocationWhenInUseUsageDescription</key>
    <string>需要位置權限以掃描藍牙裝置</string>
</dict>
</plist>
```

---

# 📱 Flutter 端使用方法

## 建立 Dart 包裝類別

在 `lib/data/datasources/health_calculate_device_id.dart`：

```dart
import 'package:flutter/services.dart';

class HealthCalculateDeviceID {
  static const MethodChannel _channel = MethodChannel(
    'com.example.foreground_demo_pjo/health_calculate',  // ✅ 與原生一致
  );

  final int type;
  Map<String, dynamic>? _lastResult;

  HealthCalculateDeviceID(this.type) {
    _initialize();
  }

  Future<void> _initialize() async {
    try {
      await _channel.invokeMethod('initialize', {'type': type});
      print('✅ SDK 初始化完成 (type: $type)');
    } catch (e) {
      print('❌ SDK 初始化失敗: $e');
    }
  }

  /// 解析藍牙數據
  Future<Map<String, dynamic>?> splitPackage(
    Uint8List data,
    String deviceId,
  ) async {
    try {
      final result = await _channel.invokeMethod('splitPackage', {
        'data': data,
        'deviceId': deviceId,
      });

      if (result != null) {
        _lastResult = Map<String, dynamic>.from(result);
        return _lastResult;
      }
      return null;
    } catch (e) {
      print('❌ splitPackage 失敗: $e');
      return null;
    }
  }

  /// 清理設備
  Future<void> dispose(String deviceId) async {
    try {
      await _channel.invokeMethod('dispose', {'deviceId': deviceId});
      _lastResult = null;
    } catch (e) {
      print('❌ dispose 失敗: $e');
    }
  }

  /// 取得狀態
  Future<Map<String, dynamic>?> getStatus({String? deviceId}) async {
    try {
      final result = await _channel.invokeMethod('getStatus', {
        'deviceId': deviceId,
      });
      return result != null ? Map<String, dynamic>.from(result) : null;
    } catch (e) {
      print('❌ getStatus 失敗: $e');
      return null;
    }
  }

  // ═══════════════════════════════════════════════════════════════
  // Getter 方法（從快取取得）
  // ═══════════════════════════════════════════════════════════════

  int getHRValue() => _lastResult?['HRValue'] ?? 0;
  int getBRValue() => _lastResult?['BRValue'] ?? 0;
  int getGyroValueX() => _lastResult?['GyroValueX'] ?? 0;
  int getGyroValueY() => _lastResult?['GyroValueY'] ?? 0;
  int getGyroValueZ() => _lastResult?['GyroValueZ'] ?? 0;
  double getTempValue() => (_lastResult?['TempValue'] ?? 0).toDouble();
  double getHumValue() => (_lastResult?['HumValue'] ?? 0).toDouble();
  int getStepValue() => _lastResult?['StepValue'] ?? 0;
  int getPowerValue() => _lastResult?['PowerValue'] ?? 0;
  int getTimeStamp() => _lastResult?['TimeStamp'] ?? 0;
  bool getIsWearing() => _lastResult?['IsWearing'] ?? false;
  int getPetPoseValue() => _lastResult?['PetPoseValue'] ?? 0;

  List<double> getHRFiltered() {
    final data = _lastResult?['HRFiltered'];
    if (data is List) {
      return data.map((e) => (e as num).toDouble()).toList();
    }
    return [];
  }

  List<double> getBRFiltered() {
    final data = _lastResult?['BRFiltered'];
    if (data is List) {
      return data.map((e) => (e as num).toDouble()).toList();
    }
    return [];
  }

  List<int> getRawData() {
    final data = _lastResult?['RawData'];
    if (data is List) {
      return data.map((e) => (e as num).toInt()).toList();
    }
    return [];
  }

  List<double>? getFFTOut() {
    final data = _lastResult?['FFTOut'];
    if (data is List) {
      return data.map((e) => (e as num).toDouble()).toList();
    }
    return null;
  }
}
```

---

# 💡 使用範例

## 範例 1：前景使用（一般頁面）

```dart
class BleTestPage extends StatefulWidget {
  @override
  _BleTestPageState createState() => _BleTestPageState();
}

class _BleTestPageState extends State<BleTestPage> {
  final _sdk = HealthCalculateDeviceID(3);  // type = 3

  int _hr = 0;
  int _br = 0;
  bool _wearing = false;

  void _subscribeToCharacteristic(BluetoothCharacteristic characteristic) {
    characteristic.setNotifyValue(true);
    characteristic.lastValueStream.listen((value) async {
      if (value.isNotEmpty) {
        // ✅ 呼叫 SDK 解析藍牙數據
        final result = await _sdk.splitPackage(
          Uint8List.fromList(value),
          characteristic.deviceId.toString(),
        );

        if (result != null) {
          setState(() {
            _hr = _sdk.getHRValue();
            _br = _sdk.getBRValue();
            _wearing = _sdk.getIsWearing();
          });

          print('心率: $_hr, 呼吸率: $_br, 佩戴: $_wearing');
        }
      }
    });
  }

  @override
  void dispose() {
    _sdk.dispose('你的設備ID');
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('健康監測')),
      body: Column(
        children: [
          Text('心率: $_hr bpm'),
          Text('呼吸率: $_br bpm'),
          Text('佩戴狀態: ${_wearing ? "佩戴中" : "未佩戴"}'),
        ],
      ),
    );
  }
}
```

## 範例 2：背景使用（ForegroundTask）

```dart
@pragma('vm:entry-point')
class BleTaskHandler extends TaskHandler {
  // ✅ 在背景 isolate 建立 SDK 實例
  final _sdk = HealthCalculateDeviceID(3);

  @override
  Future<void> onStart(DateTime timestamp, TaskStarter starter) async {
    print('✅ 背景服務啟動');
  }

  @override
  void onRepeatEvent(DateTime timestamp) {
    // 每秒觸發一次
  }

  // ✅ 接收前景傳來的藍牙數據
  @override
  void onReceiveData(Object data) async {
    if (data is Map) {
      final bleData = data['bleData'] as Uint8List;
      final deviceId = data['deviceId'] as String;

      // ✅ 在背景呼叫 SDK
      final result = await _sdk.splitPackage(bleData, deviceId);

      if (result != null) {
        final hr = _sdk.getHRValue();
        final br = _sdk.getBRValue();
        final wearing = _sdk.getIsWearing();

        print('[背景] 心率: $hr, 呼吸率: $br, 佩戴: $wearing');

        // ✅ 傳回前景更新 UI
        FlutterForegroundTask.sendDataToMain({
          'hr': hr,
          'br': br,
          'wearing': wearing,
          'timestamp': DateTime.now().millisecondsSinceEpoch,
        });
      }
    }
  }

  @override
  Future<void> onDestroy(DateTime timestamp) async {
    await _sdk.dispose('你的設備ID');
    print('✅ 背景服務已清理');
  }
}
```

## 範例 3：多設備同時管理

```dart
class MultiDeviceManager {
  final _sdk = HealthCalculateDeviceID(3);
  final Map<String, StreamSubscription> _subscriptions = {};

  void addDevice(BluetoothCharacteristic characteristic) {
    final deviceId = characteristic.deviceId.toString();

    final subscription = characteristic.lastValueStream.listen((value) async {
      if (value.isNotEmpty) {
        // ✅ 每個設備獨立處理
        await _sdk.splitPackage(Uint8List.fromList(value), deviceId);

        print('設備 $deviceId - 心率: ${_sdk.getHRValue()}');
      }
    });

    _subscriptions[deviceId] = subscription;
  }

  void removeDevice(String deviceId) async {
    await _subscriptions[deviceId]?.cancel();
    _subscriptions.remove(deviceId);
    await _sdk.dispose(deviceId);
  }

  void disposeAll() async {
    for (var subscription in _subscriptions.values) {
      await subscription.cancel();
    }
    _subscriptions.clear();
    await _sdk.dispose('');  // 清理所有設備
  }
}
```

---

# 🔧 常見問題排解

## ❌ Android: `ClassNotFoundException: HealthCalculate`

**錯誤訊息**：
```
java.lang.ClassNotFoundException: com.itri.multible.itriuwbhr32hz.HealthCalculate
```

**原因**：SDK JAR 檔沒有正確加入專案

**解決方法**：
1. 確認 `android/app/libs/itriHRBR_new.jar` 存在
2. 檢查 `build.gradle` 有 `implementation fileTree(dir: 'libs', include: ['*.jar'])`
3. 執行：
   ```bash
   flutter clean
   flutter pub get
   cd android && ./gradlew clean && cd ..
   flutter run
   ```

---

## ❌ iOS: `Module 'ITRIHRBR' not found`

**錯誤訊息**：
```swift
import ITRIHRBR  // ❌ Module 'ITRIHRBR' not found
```

**原因**：Framework 沒有正確嵌入到專案

**解決方法**：
1. 打開 Xcode: `open ios/Runner.xcworkspace`
2. 檢查 `General` → `Frameworks, Libraries, and Embedded Content`
3. 確認 `ITRIHRBR.framework` 存在且設為 **`Embed & Sign`**
4. 如果不存在，重新執行「iOS 設定步驟 2」
5. 執行：
   ```bash
   cd ios
   pod install
   cd ..
   flutter clean
   flutter run
   ```

---

## ❌ iOS: `Unrecognized selector sent to instance`

**錯誤訊息**：
```
-[GeneratedPluginRegistrant HealthCalculatePlugin]: unrecognized selector sent to instance
```

**原因**：Plugin 沒有正確註冊到 ForegroundTask

**解決方法**：

檢查 `ios/Runner/AppDelegate.swift` 是否包含：

```swift
func registerPlugins(registry: FlutterPluginRegistry) {
  GeneratedPluginRegistrant.register(with: registry)

  // ✅ 確認這兩行存在
  if let registrar = registry.registrar(forPlugin: "HealthCalculatePlugin") {
    HealthCalculatePlugin.register(with: registrar)
  }
}

// ✅ 確認這行存在（在 didFinishLaunchingWithOptions 中）
FlutterForegroundTaskPlugin.setPluginRegistrantCallback(registerPlugins)
```

---

## ❌ 背景 isolate 呼叫 Plugin 失敗

**錯誤訊息**：
```
MissingPluginException(No implementation found for method splitPackage)
```

**原因**：背景 isolate 無法找到 Plugin

**解決方法**：

**Android**：
- 確保使用 `object SdkManager`（全局單例）
- 檢查 `MainActivity.kt` 有註冊 Plugin

**iOS**：
- 確保 `AppDelegate.swift` 有 `registerPlugins` 函數
- 確保 `setPluginRegistrantCallback` 被呼叫

---

## ❌ 數據長度不足錯誤

**錯誤訊息**：
```
Data length 10 is less than required 17 bytes
```

**原因**：藍牙數據包不完整

**解決方法**：
1. 檢查藍牙特徵值是否正確（通常是 `FFF4`）
2. 確認設備有正常發送數據
3. 在呼叫前檢查數據長度：
   ```dart
   if (value.length >= 17) {
     await _sdk.splitPackage(Uint8List.fromList(value), deviceId);
   } else {
     print('數據長度不足: ${value.length}');
   }
   ```

---

# ✅ 設定完成檢查清單

## Android
- [ ] `android/app/libs/itriHRBR_new.jar` 檔案存在
- [ ] `build.gradle` 包含 `implementation fileTree(...)`
- [ ] `SdkManager.kt` 已建立
- [ ] `HealthCalculatePlugin.kt` 已建立
- [ ] `MainActivity.kt` 有註冊 Plugin
- [ ] Package name 已更新為你的專案名稱
- [ ] Channel name 已更新

## iOS
- [ ] `ios/libs/ITRIHRBR.framework` 檔案存在
- [ ] Xcode 中 Framework 設為 `Embed & Sign`
- [ ] `HealthCalculatePlugin.swift` 已建立
- [ ] `AppDelegate.swift` 有 `registerPlugins` 函數
- [ ] `registerPlugins` 包含 `HealthCalculatePlugin.register`
- [ ] `pod install` 已執行
- [ ] Channel name 已更新

## Flutter
- [ ] `HealthCalculateDeviceID` Dart 類別已建立
- [ ] MethodChannel 名稱與原生一致
- [ ] 使用時有呼叫 `splitPackage(data, deviceId)`
- [ ] 離開時有呼叫 `dispose(deviceId)`

---

# 📚 API 參考

## HealthCalculateDeviceID

### 建構函數
```dart
HealthCalculateDeviceID(int type)
```
- `type`: SDK 類型，通常為 `3`

### 方法

#### splitPackage
```dart
Future<Map<String, dynamic>?> splitPackage(Uint8List data, String deviceId)
```
解析藍牙數據包。

**參數**：
- `data`: 藍牙數據（至少 17 bytes）
- `deviceId`: 設備唯一 ID

**回傳**：包含所有健康數據的 Map，失敗時回傳 `null`

#### dispose
```dart
Future<void> dispose(String deviceId)
```
清理特定設備的 SDK 實例。

**參數**：
- `deviceId`: 要清理的設備 ID

#### getStatus
```dart
Future<Map<String, dynamic>?> getStatus({String? deviceId})
```
取得 SDK 狀態資訊。

**參數**：
- `deviceId`: 可選，指定設備 ID

**回傳**：狀態資訊，包含：
- `hasInstance`: 是否有實例
- `totalInstances`: 總實例數
- `deviceIds`: 所有設備 ID 列表

### Getter 方法

| 方法 | 類型 | 說明 |
|------|------|------|
| `getHRValue()` | int | 心率 (bpm) |
| `getBRValue()` | int | 呼吸率 (bpm) |
| `getTempValue()` | double | 體溫 (°C) |
| `getPowerValue()` | int | 電量 (%) |
| `getIsWearing()` | bool | 是否佩戴 |
| `getStepValue()` | int | 步數 |
| `getGyroValueX/Y/Z()` | int | 陀螺儀數值 |
| `getHRFiltered()` | List\<double\> | 心率濾波數據 |
| `getBRFiltered()` | List\<double\> | 呼吸濾波數據 |
| `getRawData()` | List\<int\> | 原始數據 |
| `getFFTOut()` | List\<double\>? | FFT 輸出 |

---

# 🎓 進階主題

## 線程安全設計

### Android
- 使用 `object SdkManager` 確保全局單例
- 每個設備有獨立的 `synchronized` 鎖
- 主執行緒和背景執行緒共用同一個實例

### iOS
- 使用 `NSLock` 保護字典操作
- 延遲初始化減少記憶體佔用
- SDK 呼叫不上鎖（SDK 內部有線程安全機制）

## 效能優化

### 減少記憶體使用
- 使用延遲初始化，只在需要時建立 SDK 實例
- 離開頁面時呼叫 `dispose()` 清理資源

### 減少處理延遲
- Android: 使用 `synchronized` 而非全局鎖
- iOS: 只在字典操作時上鎖
- 每個設備獨立處理，互不干擾

---

# 📄 授權

本 Plugin 使用工研院 ITRIHRBR SDK，請遵守相關授權條款。

---

# 📞 支援

如有問題，請檢查：
1. 本文件的「常見問題排解」章節
2. 「設定完成檢查清單」
3. 主專案的相關實作範例

---

**最後更新**: 2026-01-16
