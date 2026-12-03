# Nand2Tetris Project 12: Jack Operating System (Jack OS)

本專案為 **Nand2Tetris（*The Elements of Computing Systems*, 2nd Edition）第 12 章** 的作業系統實作。**Jack OS** 以 Jack 高階語言撰寫並編譯為 VM 位元組碼，位於應用程式與 Hack 虛擬機／硬體平台之間，負責提供數學運算、動態記憶體管理、抽象資料型別（字串與陣列）、點陣與向量繪圖、文字終端輸出、鍵盤驅動以及系統啟動與錯誤控制等核心執行期服務。

---

## 系統架構與記憶體配置

### 軟體分層定位

```text
+---------------------------------------------------+
|          Jack Application (Main.jack, ...)        |
+-------------------------+-------------------------+
                          | 呼叫 OS API
+-------------------------v-------------------------+
|       Jack Operating System (8 Core Classes)      |
|  Math | Memory | Screen | Output | Keyboard | ... |
+-------------------------+-------------------------+
                          | JackCompiler 編譯 (*.vm)
+-------------------------v-------------------------+
|            VM Emulator / VM Translator            |
+-------------------------+-------------------------+
                          | Assembler (*.hack)
+-------------------------v-------------------------+
|       Hack Hardware Platform (CPU, RAM, I/O)      |
+---------------------------------------------------+
```

### Hack RAM 記憶體映射（Memory Map）

Jack OS 透過記憶體映射（Memory-Mapped I/O）與指標操作直接管理 16-bit Hack RAM（位址空間 `0` – `32767`）：

| 位址範圍（Word） | 容量 | 用途說明 |
| :--- | :--- | :--- |
| `0 – 15` | 16 words | 虛擬暫存器（`SP`, `LCL`, `ARG`, `THIS`, `THAT`, `R0–R15`） |
| `16 – 255` | 240 words | 靜態變數區（Static Variables） |
| `256 – 2047` | 1,792 words | 虛擬機堆疊區（VM Stack） |
| `2048 – 16383` | 14,336 words | 動態配置堆積區（Heap，由 `Memory` 模組管理） |
| `16384 – 24575` | 8,192 words | 螢幕記憶體映射（$512 \times 256$ 單色像素，每列 32 words） |
| `24576` | 1 word | 鍵盤記憶體映射（即時反映當前按下的按鍵掃描碼） |

---

## 專案目錄結構

```text
12/
├── Math.jack          # 整數乘除、平方根與基本數學函式
├── Memory.jack        # 底層 RAM 讀寫 (peek/poke) 與 Heap 動態配置 (alloc/deAlloc)
├── Screen.jack        # 像素、直線、矩形與圓形繪圖驅動
├── Output.jack        # 8×11 點陣字型渲染與 23×64 文字終端輸出
├── Keyboard.jack      # 鍵盤輪詢與阻塞式字元／字串／整數輸入
├── String.jack        # 動態字串物件與整數－ASCII 雙向轉換
├── Array.jack         # 動態陣列配置與釋放
├── Sys.jack           # OS 初始化啟動流程、停機、延遲與錯誤處理
└── README.md          # 專案說明文件
```

---

## 核心模組與演算法設計

### 1. `Math.jack` — 高效整數數學運算

Hack CPU 與 ALU 僅原生支援加法與減法，因此乘、除與開根號皆由軟體層實作，並將時間複雜度最佳化至與位元寬度成正比的 $O(n) = O(1)$（16-bit）：

* **公開介面：**
  * `function void init()`
  * `function int abs(int x)`
  * `function int multiply(int x, int y)`
  * `function int divide(int x, int y)`
  * `function int min(int x, int y)`
  * `function int max(int x, int y)`
  * `function int sqrt(int x)`
* **核心實作：**
  * **位移加法乘法（`multiply`）：** 透過 `Math.init()` 預先建立 `twoToThe[0..15]`（$2^0$ 至 $2^{15}$）查找表，逐位檢查乘數 `y` 的第 $i$ 個 bit 並累加位移後的 `xShifted`，取代 $O(y)$ 的重複加法，且天然相容二補數負數與溢位截斷。
  * **遞迴長除法（`divide`）：** 依據 $x / y = 2 \cdot ((x / 2) / y)$ 遞迴計算商數（$O(\log_2 x)$），先記錄正負號後以絕對值運算，並透過 `y < 0` 偵測 `2 * y` 造成的 16-bit 有號整數溢位。
  * **二元搜尋平方根（`sqrt`）：** 從 $j = 7$ 遞減至 $0$ 逐位測試 $(y + 2^j)^2 \le x$，在區間 $[0, 2^8 - 1]$ 內求得滿足 $y^2 \le x < (y+1)^2$ 的整數解，並以 `(y + 2^j)^2 > 0` 防止平方運算溢位。

---

### 2. `Memory.jack` — 記憶體存取與 Heap 動態管理

* **公開介面：**
  * `function void init()`
  * `function int peek(int address)`
  * `function void poke(int address, int value)`
  * `function Array alloc(int size)`
  * `function void deAlloc(Array o)`
* **核心實作：**
  * **直接 RAM 存取（`peek` / `poke`）：** 利用 Jack 語言弱型別特性，在 `Memory.init()` 中設定 `let ram = 0;`，使 `ram[address]` 直接對應實體位址 `RAM[0 + address]`。
  * **鏈結串列堆積管理（`alloc` / `deAlloc`）：**
    * Heap 起始於 `2048`，初始可用長度為 `14334`（扣除 2-word 標頭）。
    * 每個空閒區塊（Segment）包含 2 個標頭欄位：`next`（下一空閒區塊位址）與 `length`（可用字組長度）。
    * `alloc(size)` 使用 **First-Fit** 或 **Best-Fit** 策略在 `freeList` 中尋找滿足 `segment.size >= size + 2` 的區塊，切分後回傳資料區起始位址（`block + 2`）。
    * `deAlloc(o)` 透過 `o - 2` 找回區塊標頭並重新串接回 `freeList`（可搭配相鄰空閒區塊合併以減少外部碎裂）。

---

### 3. `Screen.jack` — 向量與點陣繪圖驅動

* **公開介面：**
  * `function void init()`
  * `function void clearScreen()`
  * `function void setColor(boolean b)`
  * `function void drawPixel(int x, int y)`
  * `function void drawLine(int x1, int y1, int x2, int y2)`
  * `function void drawRectangle(int x1, int y1, int x2, int y2)`
  * `function void drawCircle(int x, int y, int r)`
* **核心實作：**
  * **像素定址（`drawPixel`）：** 螢幕解析度為 $512 \times 256$（每列 32 個 16-bit word，LSB 對應最左側像素）。座標 $(x, y)$ 對應位址 `16384 + 32 * y + (x / 16)`，透過位元遮罩修改第 `x % 16` 個 bit（`true` 為黑／`1`，`false` 為白／`0`）。
  * **純整數直線繪製（`drawLine`）：** 採用 Bresenham 概念的增量判別式 `diff = a * dy - b * dx` 決定向右或向上／下步進，全程無浮點數運算；針對水平線段額外提供 16-bit word 批次寫入加速。
  * **矩形與圓形（`drawRectangle` / `drawCircle`）：** 以水平線段掃描填滿；繪製圓形時沿垂直偏移 $dy \in [-r, r]$ 計算弦半長 $\sqrt{r^2 - dy^2}$（限制 $r \le 181$ 以避免 $r^2$ 溢位）。

---

### 4. `Output.jack` — 文字終端與字型渲染

* **公開介面：**
  * `function void init()`
  * `function void moveCursor(int i, int j)`
  * `function void printChar(char c)`
  * `function void printString(String s)`
  * `function void printInt(int i)`
  * `function void println()`
  * `function void backSpace()`
* **核心實作：**
  * 內建標準 ASCII 可列印字元的 **$8 \times 11$ 像素點陣字型表**。
  * 將 $512 \times 256$ 畫面劃分為 **23 列（`row 0..22`）× 64 行（`col 0..63`）** 的文字網格，自動處理字元輸出後的游標前進與換行。

---

### 5. `Keyboard.jack` — 鍵盤輸入驅動

* **公開介面：**
  * `function void init()`
  * `function char keyPressed()`
  * `function char readChar()`
  * `function String readLine(String message)`
  * `function int readInt(String message)`
* **核心實作：**
  * `keyPressed()` 直接讀取 `Memory.peek(24576)`，無按鍵時回傳 `0`。
  * `readChar()` 顯示游標並等待按鍵按下、記錄鍵碼、等待按鍵放開後回顯字元，避免單次按鍵重複觸發。
  * `readLine()` 與 `readInt()` 支援即時退格刪除（`String.backSpace()` = `129`）與換行確認（`String.newLine()` = `128`）。

---

### 6. `String.jack` 與 `Array.jack` — 抽象資料型別

* **`String.jack`：** 管理動態配置的字元陣列與當前長度，提供 `charAt`、`setCharAt`、`appendChar`、`eraseLastChar`、`intValue`（ASCII 轉有號整數）、`setInt`（整數轉十進位字串），以及特殊字元常數函式（`newLine() = 128`、`backSpace() = 129`、`doubleQuote() = 34`）。
* **`Array.jack`：** 無實體欄位，透過靜態函式 `Array.new(size)` 直接呼叫 `Memory.alloc(size)` 回傳連續記憶體基底位址，並以 `dispose()` 呼叫 `Memory.deAlloc(this)` 回收。

---

### 7. `Sys.jack` — 系統啟動與執行生命週期

* **公開介面：**
  * `function void init()`
  * `function void halt()`
  * `function void error(int errorCode)`
  * `function void wait(int duration)`
* **核心實作：**
  * `Sys.init()` 為 VM 啟動後的第一個進入點，依相依順序初始化各子系統（`Memory.init()` → `Math.init()` → `Screen.init()` → `Output.init()` → `Keyboard.init()`），隨後呼叫使用者程式的 `Main.main()`，並在執行完畢後呼叫 `Sys.halt()` 進入無窮迴圈安全停機。
  * `Sys.error(errorCode)` 於畫面輸出 `ERR<errorCode>` 後立即停機。

---

## 編譯與測試方式

Nand2Tetris 官方為每個 OS 類別提供獨立的測試專案（`MathTest`、`MemoryTest`、`ScreenTest`、`OutputTest`、`KeyboardTest`、`StringTest`、`ArrayTest`、`SysTest`）。

### 測試步驟

1. **編譯目標 OS 類別：**
   將實作完成的 `.jack` 檔案複製到對應的測試目錄中（例如將 `Math.jack` 放入 `projects/12/MathTest/`），使用 `JackCompiler` 編譯整個目錄：
   ```bash
   JackCompiler projects/12/MathTest
   ```
   > 編譯器會將目錄內的 `Main.jack` 與你的 `Math.jack` 編譯為 `.vm` 檔；其餘未放入目錄的 OS 類別，VM Emulator 會自動使用內建版本（Built-in OS）執行。

2. **在 VM Emulator 中執行驗證：**
   * 開啟 **VM Emulator**，載入該測試目錄（如 `projects/12/MathTest`）。
   * 載入對應的測試腳本（如 `MathTest.tst`）並執行，比對輸出結果是否與 `MathTest.cmp` 一致（無需測試腳本的互動測試如 `ScreenTest`、`OutputTest`、`KeyboardTest` 可直接全速執行觀察畫面與輸入行為）。

3. **完整整合測試：**
   將全部 8 個 `.jack` 檔案放入任一完整 Jack 應用程式（如 `Pong`）目錄中一併編譯並於 VM Emulator 執行，驗證所有自製 OS 模組協同運作正常。

---

## 標準系統錯誤碼參考（`Sys.error`）

| 錯誤碼 | 觸發函式 | 錯誤原因 |
| :---: | :--- | :--- |
| `1` | `Sys.wait` | 等待時間（`duration`）必須為正數 |
| `2` | `Array.new` | 陣列大小（`size`）必須大於 `0` |
| `3` | `Math.divide` | 除數為零（Division by zero） |
| `4` | `Math.sqrt` | 無法對負數計算實數平方根 |
| `5` | `Memory.alloc` | 配置的記憶體大小必須大於 `0` |
| `6` | `Memory.alloc` | Heap 剩餘連續空間不足（Heap overflow） |
| `7` | `Screen.drawPixel` | 像素座標超出螢幕範圍（`0 <= x < 512`, `0 <= y < 256`） |
| `8` | `Screen.drawLine` | 直線端點座標超出螢幕範圍 |
| `9` | `Screen.drawRectangle` | 矩形座標超出螢幕範圍 |
| `12` | `Screen.drawCircle` | 圓心座標或半徑超出螢幕範圍 |
| `13` | `Screen.drawCircle` | 圓形半徑過大導致運算溢位 |
| `14` | `String.new` | 字串最大長度（`maxLength`）不可為負數 |
| `15` | `String.charAt` | 字串索引超出範圍 |
| `16` | `String.setCharAt` | 字串索引超出範圍 |
| `17` | `String.appendChar` | 字串已達最大容量上限 |
| `18` | `String.eraseLastChar` | 無法從空字串移除字元 |
| `19` | `String.setInt` | 字串容量不足以容納轉換後的整數字串 |
| `20` | `Output.moveCursor` | 游標位置超出終端範圍（`0 <= row < 23`, `0 <= col < 64`） |