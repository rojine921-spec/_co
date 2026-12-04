# 第 13 週：Nand2Tetris 作業系統（Issue #20）

##AI 輔助學習與理解說明
本次作業使用 AI 工具（ChatGPT）輔助學習 Nand2Tetris 第 12 章的 Jack OS 作業系統，協助整理系統架構、八個模組的功能，以及各模組的運作原理。

## 1. 作業系統概述

Nand2Tetris 的 Jack OS 是以 Jack 語言實作的系統函式庫，建立在 Hack 電腦架構之上。它將硬體操作封裝成 API，讓應用程式可以呼叫函式完成記憶體配置、數學運算、文字輸出、圖形繪製與鍵盤輸入，而不必直接操作硬體。

它不同於 Windows 或 Linux，並未提供多工排程、虛擬記憶體、檔案系統或使用者權限隔離，主要用於理解軟體與硬體如何共同運作。

## 2. 整體架構

```mermaid
flowchart TD
    A[Jack 應用程式 Main.jack] --> B[Jack OS API]
    A --> C[Jack Compiler]
    B --> C
    C --> D[VM Code]
    D --> E[VM Translator]
    E --> F[Hack Assembly]
    F --> G[Assembler]
    G --> H[Hack 機器碼]
    H --> I[CPU / RAM / Screen / Keyboard]
```

應用程式與 OS 的 Jack 原始碼都可以透過 Jack Compiler 編譯成 VM 指令，再轉譯成 Hack 組合語言與機器碼。開發時也可直接用 VM Emulator 執行 VM 程式。

## 3. 八個作業系統模組

| 模組 | 主要 API | 功能 |
| --- | --- | --- |
| Memory | `peek`, `poke`, `alloc`, `deAlloc` | 記憶體讀寫、動態配置與回收 |
| Array | `new`, `dispose` | 建立及釋放陣列 |
| Math | `multiply`, `divide`, `sqrt`, `abs`, `min`, `max` | 數學運算 |
| String | `new`, `appendChar`, `charAt`, `intValue`, `setInt` | 字串儲存及轉換 |
| Screen | `drawPixel`, `drawLine`, `drawRectangle`, `drawCircle` | 圖形繪製 |
| Output | `printChar`, `printString`, `printInt`, `moveCursor` | 文字顯示與游標管理 |
| Keyboard | `keyPressed`, `readChar`, `readLine`, `readInt` | 鍵盤輸入 |
| Sys | `init`, `halt`, `wait`, `error` | 系統初始化、停止、延遲與錯誤處理 |

## 4. 設計與運作原理

以下說明官方 API 與常見的 Jack OS 實作方式；不同版本的演算法細節可能不同。

### 4.1 Memory：記憶體管理

Hack 使用 16 位元的記憶體字組。`Memory.peek(address)` 讀取指定位置，`Memory.poke(address, value)` 寫入指定位置。`Memory.alloc(size)` 從 heap 尋找可用區塊，配置空間並回傳起始位址；`Memory.deAlloc` 則將區塊歸還。典型實作使用空閒區塊串列，記錄區塊大小與下一個區塊的位置，必要時分割區塊；回收時可合併相鄰空閒區塊以減少碎片。

| 位址（十進位） | 用途 |
| --- | --- |
| 0–15 | VM 指標與暫存區 |
| 16–255 | Static 等保留區 |
| 256–2047 | Stack（慣用範圍） |
| 2048–16383 | Heap |
| 16384–24575 | Screen |
| 24576 | Keyboard |

### 4.2 Array：陣列管理

陣列使用連續的記憶體空間。`Array.new(n)` 透過 `Memory.alloc(n)` 配置 n 個字組，索引 i 的位置就是基底位址加 i。`dispose()` 呼叫記憶體回收函式。Jack 不會自動進行陣列界限檢查，因此程式需要自行確保索引有效。

### 4.3 Math：數學運算

Hack ALU 沒有直接提供乘法與除法指令，因此 OS 必須以軟體完成。乘法可逐一檢查乘數的二進位位元，將被乘數反覆倍增，遇到 1 就累加。例如 13 × 6 = 26 + 52 = 78。除法可利用倍增與減法找出整數商；平方根可逐位元搜尋不超過輸入值的最大整數平方根。運算受 16 位元整數範圍限制。

### 4.4 String：字串處理

字串物件通常維護字元陣列、目前長度與容量。`appendChar` 加入字元並更新長度，`charAt` 依索引取出字元，`eraseLastChar` 縮短字串。`intValue` 可逐字讀取數字並以乘十加新數字的方式轉成整數；`setInt` 則反向轉換。`dispose` 釋放相關空間。

### 4.5 Screen：圖形繪製

Hack 螢幕解析度為 512 × 256，每個像素以 1 個位元表示。每個 RAM 字組控制 16 個水平像素，因此每列有 32 個字組。像素 (x, y) 對應：

```text
address = 16384 + y * 32 + floor(x / 16)
bit = x mod 16
```

`drawPixel` 使用位元遮罩修改指定像素，而不影響同一字組的其他像素。黑色為 1，白色為 0。直線可利用整數誤差累加決定下一個像素，矩形可逐列畫水平線，圓形可依圓方程式計算每列的水平範圍。

例如 (20, 2) 位於 RAM[16449] 的第 4 位元（最低位元為第 0 位）。

### 4.6 Output：文字輸出

Hack 沒有獨立文字顯示硬體，文字是透過字型點陣繪製在螢幕上。典型 Jack OS 使用 8 × 11 像素的字元格，形成 64 欄、23 列。`printChar` 查找字元點陣、寫入螢幕記憶體並移動游標；`printString` 逐字呼叫文字輸出，`printInt` 先轉換數字再輸出。

### 4.7 Keyboard：鍵盤輸入

鍵盤狀態映射到 RAM[24576]。沒有按鍵時為 0，有按鍵時為對應的鍵碼。`keyPressed` 直接讀取狀態；`readChar` 利用輪詢等待按下及放開按鍵，避免一次按鍵被反覆讀取。`readLine` 累積字元直到 Enter，並處理退格；`readInt` 將輸入字串轉成整數。

### 4.8 Sys：系統控制

VM bootstrap 設定堆疊指標 SP = 256，呼叫 `Sys.init()`。系統初始化 Memory、Math、Screen、Output、Keyboard 等必要服務後，呼叫 `Main.main()`。主程式返回後由 `Sys.halt()` 停止正常執行流程。`Sys.wait()` 提供延遲，純 Jack 實作通常利用迴圈等待；`Sys.error()` 顯示錯誤碼並停止程式。

## 5. 程式執行範例

```jack
class Main {
    function void main() {
        var int number;
        let number = 6 * 7;
        do Output.printString("Result: ");
        do Output.printInt(number);
        do Output.println();
        do Screen.setColor(true);
        do Screen.drawRectangle(10, 30, 100, 50);
        return;
    }
}
```

執行時，編譯器將乘法轉成 `Math.multiply` 呼叫，字串常值則透過 `String.new` 與 `String.appendChar` 建立。`Output` 將結果顯示成文字，`Screen` 修改螢幕映射記憶體畫出矩形。預期顯示 `Result: 42` 與黑色矩形。

## 6. 測試方式

1. 使用 Jack Compiler 編譯各模組及對應的 Main.jack 測試程式。
2. 使用 VM Emulator 載入編譯結果。
3. Memory、Array、Math 可透過官方 `.tst` 與 `.cmp` 檔比對結果。
4. Screen、Output、String、Keyboard、Sys 可依官方測試說明觀察輸出或操作結果。
5. 將完整 OS 與 Pong 遊戲一起編譯，進行整合測試。

VM Emulator 提供內建 OS；如果載入的 VM 程式包含同名 OS 函式，會優先執行該 VM 實作。因此可以逐一測試各模組。

本 README 的範例及測試流程為說明用途，尚未實際執行測試。

## 7. 結論

Jack OS 展示了如何利用基本的 CPU 指令、記憶體及軟體演算法建立高階系統服務。透過模組化與 API 封裝，應用程式能專注於功能，不必了解每一次底層硬體操作。這也串連了 Nand2Tetris 前面所學的邏輯電路、CPU、組譯器、VM Translator 與 Jack Compiler，形成完整的電腦系統。

## 8. 參考資料

- [老師提供的 GitHub：nand2tetris/12](https://github.com/ccc115a/co/tree/main/nand2tetris/12)
- [老師提供的 Google Drive 教材](https://drive.google.com/file/d/137PiYjt4CAZ3ROWiD0DJ8XMUbMM0_VHR/view)
- [Nand2Tetris 官方 Project 12：The Operating System](https://www.nand2tetris.org/project12)

資料範圍：已核對官方 Project 12 說明；老師提供的兩個連結本次無法讀取，因此未逐行驗證指定版本原始碼，以上演算法為典型實作說明。
