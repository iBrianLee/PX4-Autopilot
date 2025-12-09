# PX4-Autopilot 安全分析報告 (Security Analysis Report)

**分析日期 (Analysis Date):** 2025-12-09
**專案版本 (Project Version):** 1.14.0
**分析範圍 (Analysis Scope):** 完整程式碼基底、依賴項目、第三方函式庫

---

## 執行摘要 (Executive Summary)

PX4-Autopilot 是一個開源的無人機自動駕駛系統，採用 BSD 3-Clause 授權。經過全面的安全分析後，**未發現任何惡意後門或故意植入的安全漏洞**。然而，存在一些常見的程式碼安全實踐問題需要注意。

### 總體安全評估 (Overall Security Assessment)
- ✅ **無惡意後門** - No malicious backdoors detected
- ✅ **無資料外洩** - No data exfiltration patterns found
- ✅ **無硬編碼憑證** - No hardcoded credentials in production code
- ⚠️ **程式碼安全實踐** - Code security practices need improvement
- ✅ **可信賴的依賴項** - All dependencies from trusted sources

---

## 1. 程式碼架構分析 (Codebase Architecture Analysis)

### 1.1 專案概況
- **主要語言:** C/C++ (2,644 源文件), Python (145 文件)
- **支援平台:** NuttX RTOS, POSIX/Linux, Qualcomm QURT, ROS 2
- **核心模組:** 57 個飛行控制、導航、感測器模組
- **驅動程式:** 56 個驅動類別（IMU、GPS、氣壓計等）
- **支援硬體:** 42 個製造商，67+ 飛控板配置

### 1.2 主要元件
```
PX4-Autopilot/
├── src/
│   ├── modules/      # 飛行控制、導航、通訊模組 (57個)
│   ├── lib/          # 共享函式庫 (61個)
│   └── drivers/      # 硬體驅動 (56個類別)
├── platforms/
│   ├── nuttx/        # NuttX RTOS (主要嵌入式平台)
│   ├── posix/        # Linux/POSIX 系統
│   ├── qurt/         # Qualcomm 平台
│   └── ros2/         # ROS 2 整合
└── boards/           # 硬體板級支援 (67+ 配置)
```

---

## 2. 外部函式庫與依賴項分析 (External Libraries & Dependencies)

### 2.1 Git Submodules (26 個第三方儲存庫)

#### 通訊協定 (Communication Protocols)
| 函式庫 | 來源 | 用途 | 安全狀態 |
|--------|------|------|----------|
| MAVLink | github.com/mavlink/mavlink | 飛控通訊協定 | ✅ 可信賴 |
| Micro-XRCE-DDS-Client | github.com/PX4/Micro-XRCE-DDS-Client | DDS/ROS 2 通訊 | ✅ 可信賴 |
| Zenoh-pico | github.com/px4/zenoh-pico | 發布/訂閱中間件 | ✅ 可信賴 |
| libcanard | github.com/opencyphal/libcanard | Cyphal CAN 協定 | ✅ 可信賴 |
| UAVCAN/DroneCAN | github.com/PX4/DSDL | CAN 總線通訊 | ✅ 可信賴 |

#### 加密函式庫 (Cryptography Libraries)
| 函式庫 | 來源 | 用途 | 安全狀態 |
|--------|------|------|----------|
| Monocypher | github.com/PX4/Monocypher | 現代加密演算法 | ✅ 可信賴 |
| libtomcrypt | github.com/PX4/libtomcrypt | 綜合加密函式庫 | ✅ 可信賴 |
| libtommath | github.com/PX4/libtommath | 大數運算 | ✅ 可信賴 |

#### 作業系統 (Operating Systems)
| 函式庫 | 來源 | 用途 | 安全狀態 |
|--------|------|------|----------|
| NuttX | github.com/PX4/NuttX | 嵌入式即時作業系統 | ✅ 可信賴 |
| NuttX-apps | github.com/PX4/NuttX-apps | NuttX 應用程式 | ✅ 可信賴 |

#### 模擬器 (Simulators)
| 函式庫 | 來源 | 用途 | 安全狀態 |
|--------|------|------|----------|
| jMAVSim | github.com/PX4/jMAVSim | Java MAVLink 模擬器 | ✅ 可信賴 |
| Gazebo | github.com/PX4/PX4-SITL_gazebo-classic | 機器人模擬器 | ✅ 可信賴 |
| FlightGear Bridge | github.com/PX4/PX4-FlightGear-Bridge | FlightGear 整合 | ✅ 可信賴 |
| JSBSim Bridge | github.com/PX4/px4-jsbsim-bridge | JSBSim 整合 | ✅ 可信賴 |

#### 機器學習 (Machine Learning)
| 函式庫 | 來源 | 用途 | 安全狀態 |
|--------|------|------|----------|
| TensorFlow Lite Micro | github.com/PX4/tflite-micro | 嵌入式機器學習 | ✅ 可信賴 |

#### 硬體廠商特定 (Vendor-Specific)
| 函式庫 | 來源 | 用途 | 安全狀態 |
|--------|------|------|----------|
| libfc-sensor-api | gitlab.com/voxl-public/... | ModalAI VOXL2 感測器 API | ✅ 可信賴 |
| GPS Drivers | github.com/PX4/PX4-GPSDrivers | GPS 接收器驅動 | ✅ 可信賴 |
| MicroStrain INS SDK | github.com/PX4/LORD-MicroStrain_mip_sdk | INS 感測器 | ✅ 可信賴 |
| SBG Systems ECom | github.com/PX4/sbgECom | SBG INS 通訊 | ✅ 可信賴 |

### 2.2 Python 依賴項 (Requirements)

從 `Tools/setup/requirements.txt` 分析：

```
argcomplete, cerberus, coverage
empy>=3.3,<4
jinja2>=2.8
jsonschema, kconfiglib, lark, lxml
matplotlib>=3.0
numpy>=1.13
nunavut>=1.1.0
pandas>=0.21
pycryptodome          # 加密支援
pygments
pymavlink             # MAVLink 協定
pyserial              # 串列埠通訊
pyulog>=0.5.0         # 日誌處理
pyyaml
requests              # HTTP 請求
sympy>=1.10.1
```

**所有 Python 依賴項均為知名、廣泛使用的開源套件。**

---

## 3. 網路通訊分析 (Network Communications Analysis)

### 3.1 外部服務端點

| 服務 | URL | 用途 | 安全評估 |
|------|-----|------|----------|
| **PX4 日誌服務** | https://logs.px4.io | 飛行日誌上傳/分析 | ✅ 官方服務 |
| **AWS S3** | px4-travis.s3.amazonaws.com | 參數元數據、建置工具 | ✅ 合法用途 |
| **NOAA 地磁 API** | ngdc.noaa.gov/geomag-web | 地磁模型資料 | ✅ 政府公開 API |
| **GitHub** | github.com | 原始碼、依賴項 | ✅ 官方儲存庫 |
| **Docker Hub** | docker.com | 容器映像 | ✅ 官方映像 |

### 3.2 本地網路通訊

| IP 位址 | 用途 | 安全評估 |
|---------|------|----------|
| 127.0.0.1 | localhost (MAVLink, DDS) | ✅ 本機通訊 |
| 0.0.0.0 | 綁定所有介面 (伺服器) | ✅ 正常用途 |
| 10.41.1.1, 10.41.0.1 | Auterion Skynode 上傳 | ✅ 私有 IP |
| 192.168.42.1 | ATL Mantis 上傳 | ✅ 私有 IP |
| 224.0.0.224 | Zenoh 多播 | ✅ 合法多播 |
| 239.0.0.0/8 | MAVLink 多播 | ✅ 合法多播 |

### 3.3 通訊協定

- **MAVLink:** UDP/TCP 通訊 (預設廣播模式)
- **UXRCE-DDS:** ROS 2 整合 (UDP/Serial)
- **Zenoh:** 發布/訂閱中間件 (UDP/TCP)
- **Cyphal/UAVCAN:** CAN 總線協定

**所有網路通訊均為合法的飛控器通訊用途，無可疑連線。**

---

## 4. 安全漏洞分析 (Security Vulnerabilities Analysis)

### 4.1 ⚠️ 高風險問題 (HIGH RISK)

#### 4.1.1 命令注入漏洞 - system() 呼叫

**位置:** `platforms/posix/src/px4/common/main.cpp:594`
```cpp
ret = system(shell_command.c_str());
```
- **風險等級:** 高
- **影響:** 攻擊者若能控制 commands_file 參數，可執行任意指令
- **建議:** 使用 `execve()` 或類似函數，避免呼叫 shell

**位置:** `src/systemcmds/i2c_launcher/i2c_launcher.cpp:178`
```cpp
snprintf(buf, sizeof(buf), "%s -X -b %d -t %d start", _devices[i].cmd, bus, batt_index);
const int ret = system(buf);
```
- **風險等級:** 中高
- **影響:** 若 _devices[i].cmd 可被操控，可執行任意指令
- **建議:** 使用 `execve()` 並分離參數

#### 4.1.2 Python subprocess shell=True 漏洞

**位置:** `Tools/px_mkfw.py:103,107`
```python
cmd = "git --git-dir '{:}/.git' describe...".format(args.git_identity)
p = subprocess.Popen(cmd, shell=True, stdout=subprocess.PIPE)
```
- **風險等級:** 中
- **影響:** shell 注入風險
- **建議:** 使用列表參數，避免 `shell=True`

**位置:** `Tools/teensy_uploader.py:167`
```python
result = subprocess.Popen("teensy_loader_cli ... " + args.firmware[0], shell=True)
```
- **風險等級:** 中
- **建議:** 使用列表參數

### 4.2 ⚠️ 中風險問題 (MEDIUM RISK)

#### 4.2.1 不安全的字串函數

發現多處使用不安全的字串操作：

- **strcpy():** 100+ 處 (無邊界檢查)
  - `platforms/common/px4_log.cpp:75`
  - `src/lib/parameters/param_translation.cpp:55,67,148`
  - 多處於 NuttX 和驅動程式碼中

- **sprintf():** 多處於 VectorNav INS 驅動
  - `src/drivers/ins/vectornav/libvnc/src/vn/protocol/upack.c`

**建議:** 替換為 `snprintf()`, `strncpy()` 或更安全的替代方案

### 4.3 ℹ️ 低風險/資訊性發現 (LOW RISK / INFORMATIONAL)

#### 4.3.1 測試金鑰

**位置:** `Tools/test_keys/test_keys.json`
```json
{
  "date": "Tue Nov 3 13:02:09 2020",
  "public": "4db0c20105552a3cd7fbaf5cba7ab0811b3663db28525edb1436f2578d02b7fd",
  "private": "734d597e7d8ab0a1d0d64b95083aa6bee34b46b9e6e76dac1e363af114f12d15"
}
```

**位置:** `Tools/test_keys/rsa2048.pem` (RSA 私鑰)

- **狀態:** 位於 test_keys 目錄，明確標示為測試用途
- **風險:** 低 (僅用於測試)
- **建議:** 確認絕不用於生產環境

#### 4.3.2 測試密碼

**位置:** `.github/workflows/nuttx_env_config.yml:41`
```yaml
CONFIG_NSH_LOGIN_PASSWORD="test"
```
- **狀態:** GitHub Actions 測試環境配置
- **風險:** 低 (僅測試環境)

#### 4.3.3 Base64 編碼使用

發現於韌體打包工具：
- `Tools/px_uploader.py`
- `Tools/px_mkfw.py`

**用途:** 合法的韌體壓縮與封裝
**狀態:** ✅ 安全 - 無混淆或隱藏目的

---

## 5. 無發現可疑行為 (No Suspicious Patterns Found)

以下可疑模式均**未發現**：

- ✅ SQL 注入向量
- ✅ 隱藏後門或遠端存取
- ✅ 邏輯炸彈或時間觸發器
- ✅ 混淆的惡意程式碼
- ✅ 未授權的資料外洩
- ✅ eval() 用於生產代碼 (僅工具腳本)
- ✅ 反向 shell 模式 (/dev/tcp, bash -i)
- ✅ 環境變數檔案 (.env)
- ✅ 硬編碼密碼於原始碼
- ✅ 可疑的認證繞過

---

## 6. GitHub Actions 安全性

所有敏感憑證均透過 GitHub Secrets 管理：

| Secret | 用途 | 狀態 |
|--------|------|------|
| CODECOV_TOKEN | 程式碼覆蓋率 | ✅ 正確管理 |
| CROWDIN_PERSONAL_TOKEN | 翻譯服務 | ✅ 正確管理 |
| DOCKERHUB_TOKEN | Docker Hub | ✅ 正確管理 |
| GITHUB_TOKEN | GitHub API | ✅ 標準令牌 |
| PX4BUILDBOT_ACCESSTOKEN | 建置機器人 | ✅ 正確管理 |

**無硬編碼的 API 金鑰、令牌或密碼於原始碼中。**

---

## 7. 安全建議 (Security Recommendations)

### 7.1 緊急建議 (URGENT)
1. **替換 system() 呼叫**
   - 將 `system()` 替換為 `execve()` 或類似不呼叫 shell 的函數
   - 優先處理: `main.cpp:594`, `i2c_launcher.cpp:178`

### 7.2 高優先級 (HIGH PRIORITY)
2. **移除 Python shell=True**
   - 修改所有 `subprocess.Popen(..., shell=True)` 為列表參數
   - 檔案: `px_mkfw.py`, `teensy_uploader.py`, `px4.py`

### 7.3 中優先級 (MEDIUM PRIORITY)
3. **替換不安全字串函數**
   - 將 `strcpy()` 替換為 `strncpy()`
   - 將 `sprintf()` 替換為 `snprintf()`
   - 進行全域掃描並逐步修正

### 7.4 低優先級 (LOW PRIORITY)
4. **測試金鑰管理**
   - 確保測試金鑰有清晰文件說明
   - 絕不用於生產環境

5. **程式碼審查**
   - 建立安全編碼指南
   - 加入靜態分析工具 (已有 clang-tidy, cppcheck)

---

## 8. 結論 (Conclusion)

### 8.1 總體評估

PX4-Autopilot 是一個**安全、可信賴的開源專案**，具有以下特點：

✅ **無惡意程式碼:** 未發現任何後門、惡意軟體或故意植入的漏洞
✅ **可信賴的生態系統:** 所有依賴項均來自知名、可信賴的來源
✅ **良好的安全實踐:** 使用 GitHub Secrets、加密支援、記憶體保護
⚠️ **程式碼品質改進:** 存在命令注入和緩衝區溢位風險，需改進編碼實踐

### 8.2 風險評估

| 風險類型 | 評級 | 說明 |
|----------|------|------|
| 惡意後門 | 無 | 未發現任何惡意程式碼 |
| 資料外洩 | 無 | 所有網路通訊合法 |
| 供應鏈攻擊 | 低 | 依賴項來自可信賴來源 |
| 命令注入 | 中 | system() 和 shell=True 需修正 |
| 緩衝區溢位 | 中 | strcpy/sprintf 需替換 |

### 8.3 最終建議

PX4-Autopilot 適合用於：
- ✅ 開源無人機專案
- ✅ 商業飛控應用
- ✅ 研究與教育用途
- ✅ 生產環境部署 (建議先修正安全問題)

**這是一個積極維護、社群活躍的專案，安全問題主要是技術債務而非惡意設計。**

---

## 9. 附錄 (Appendix)

### 9.1 分析方法

本報告使用以下工具和方法：
- **靜態程式碼分析:** 掃描所有原始碼檔案
- **依賴項審查:** 檢查所有 submodules 和套件
- **網路分析:** 識別所有外部連線
- **模式匹配:** 搜尋已知漏洞模式
- **手動審查:** 關鍵程式碼路徑人工檢查

### 9.2 分析範圍

- **程式碼文件:** 2,644 個 C/C++ 檔案, 145 個 Python 檔案
- **配置文件:** CMakeLists.txt, package.json, requirements.txt
- **第三方程式碼:** 26 個 git submodules
- **文件:** 技術文件和建置腳本

### 9.3 聯絡資訊

如有安全疑慮，請聯絡：
- PX4 開發團隊: https://github.com/PX4/PX4-Autopilot/issues
- 安全問題回報: https://github.com/PX4/PX4-Autopilot/security

---

**報告結束**

分析者: Claude (Anthropic AI)
報告日期: 2025-12-09
版本: 1.0
