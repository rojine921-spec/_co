# 第14週：請為本課程做總結（我從這門課學到什麼？） #21

- 課程：計算機結構
- 學校：國立金門大學資訊工程學系
- 教師：陳鍾誠
- 學期：115 學年上學期
- 班級：資工二
- 學號：111410505
- 姓名：翁沂慶

## AI 使用聲明與資料範圍

本篇使用 ChatGPT 協助整理歷週作業、架構流程圖與學習心得，內容依據本學期作業資料及 README 紀錄。

## 一、整條流程：從 Compiler 到 Gates

這學期透過 Nand2Tetris 的作業，我從最基本的 NAND 邏輯閘開始，逐步學習加法器、ALU、暫存器、記憶體及 CPU，再往上學習組譯器、虛擬機、編譯器與作業系統。這讓我了解高階程式是如何轉換成機器指令，最後由底層電路完成運算。

```mermaid
flowchart TD
    A["1. OS + Compiler"] -->|"Jack → VM Code"| B["2. VM：Virtual Machine"]
    B -->|"VM Translator → Assembly → Assembler → Machine Code"| C["3. Machine：CPU + Memory + Disk + I/O"]
    C --> D["4. Register + Memory + ALU"]
    D --> E["5. Gates：NAND、AND、OR、NOT、XOR"]
```

以上是由上而下的系統抽象層級。其中 OS 提供程式所需的服務，Compiler 負責翻譯程式；Disk 是一般實體電腦的儲存設備，Hack 電腦則沒有獨立的磁碟系統。

### 1.1 五個層級的輸入與輸出

| 層級 | 輸入／使用的資源 | 主要工作 | 輸出或提供的功能 |
| --- | --- | --- | --- |
| OS + Compiler | Jack 原始碼、OS API | 語法解析、程式碼生成、系統服務 | VM Code、系統函式 |
| VM | VM Code | Stack、記憶體區段、流程控制與函式呼叫的轉譯 | Hack Assembly，再由 Assembler 轉成機器碼 |
| Machine | 16 位元機器指令 | 取指令、解碼、執行、資料讀寫及 I/O | CPU 執行結果、記憶體與設備狀態 |
| Register + Memory + ALU | 二進位資料、控制訊號、時脈 | 儲存、選擇與計算 | 資料、位址、運算結果與旗標 |
| Gates | 0、1 邏輯訊號 | 布林運算 | 0、1 輸出訊號 |

### 1.2 兩種理解電腦的方向

- **由下而上（建造電腦）**：NAND → 基本邏輯閘 → 加法器與 ALU → Bit、Register、RAM → CPU、Computer → Assembler → VM Translator → Compiler、OS。
- **由上而下（追蹤程式執行）**：Jack 原始碼 → VM Code → Hack Assembly → Machine Code → CPU、Memory → Register、ALU → Gates。

這兩個方向描述同一套系統。編譯器與轉譯器是執行前的軟體轉換工具；CPU 執行機器碼時，資料路徑與控制電路同時透過底層硬體實現，並不是每一個邏輯閘都像軟體指令一樣逐一執行。OS 函式也會編譯成程式指令，並非所有程式碼都要先經過 OS 才能執行。

## 二、各層級的學習內容

### 1. OS + Compiler（作業系統與編譯器）

**對應作業：[第12週 Jack Compiler](../week12/README.md)、[第13週 Jack OS](../week13/README.md)**

Compiler 的功能是將高階語言轉換成較低階的程式指令。第12週我使用 Python 實作 Jack Compiler，學習詞法分析、語法解析、符號表，以及如何產生 VM Code。

根據第12週作業的測試紀錄，Average、ComplexArrays、ConvertToBin、Pong、Seven、Square 共 11 個 Jack 檔案皆成功編譯（11/11 PASS），但尚未驗證全部程式的實際執行結果。

第13週則認識 Jack OS 的八個模組：

| 模組 | 功能 |
| --- | --- |
| Memory | 記憶體讀寫、配置與回收 |
| Array | 建立及釋放陣列 |
| Math | 乘法、除法、平方根等數學運算 |
| String | 字串處理 |
| Screen | 螢幕及圖形繪製 |
| Output | 文字與數字輸出 |
| Keyboard | 鍵盤輸入 |
| Sys | 系統初始化、停止與錯誤處理 |

我了解到 Jack OS 是一套建立在 Hack 電腦之上的系統函式庫，透過 API 將底層硬體操作封裝起來，讓應用程式不必直接操作記憶體或螢幕。它並不像 Windows 或 Linux 一樣具備完整的多工及檔案系統。

#### 1.1 Compiler 的內部運作

[JackCompiler.py](../week12/JackCompiler.py) 將詞法分析、語法分析、符號表管理及 VM 程式碼生成整合在 Python 程式中。

```mermaid
flowchart TD
    SRC[Jack source] --> TOK[Tokenizer：切分 token]
    TOK --> PARSE[Parser：依語法解析]
    PARSE <--> SYM[Symbol Table：類別與副程式變數]
    PARSE --> GEN[產生 VM 指令]
    GEN --> VM[VM Code]
```

| 處理階段 | 作業中的具體實作 |
| --- | --- |
| Tokenizer | 使用正規表示式辨識關鍵字、識別字、整數、字串、符號，移除空白及註解 |
| Parser | `compile()`、`subroutine()`、`statements()`、`expression()`、`term()` 等方法遞迴解析 |
| Symbol Table | `cls`、`sub` 分別管理類別及副程式作用域，記錄型別、種類、索引 |
| Code Generation | `emit()` 產生 `push`、`pop`、`call`、`label` 等 VM 指令 |

Jack 變數會依種類映射至 VM 的記憶體區段：

| Jack 宣告 | VM Segment | 用途 |
| --- | --- | --- |
| `static` | `static` | 類別共用變數 |
| `field` | `this` | 物件欄位 |
| 參數 | `argument` | 函式引數 |
| `var` | `local` | 區域變數 |

例如 `let x = 7 + 8;`，若 `x` 為第一個區域變數，則可產生：

```vm
push constant 7
push constant 8
add
pop local 0
```

`if` 與 `while` 透過標籤和跳躍指令表達控制流程；建構子可呼叫 `Memory.alloc` 配置物件空間；method 將第一個 argument 設定為 `this`。Jack 的 `*`、`/` 分別轉為 `Math.multiply` 和 `Math.divide` 呼叫，因為 Hack ALU 沒有直接的乘除法指令。

#### 1.2 OS 的八大模組如何和硬體連接

| 模組 | 代表 API | 底層原理 |
| --- | --- | --- |
| [Memory](../12/Memory.jack) | `peek`、`poke`、`alloc`、`deAlloc` | 直接存取位址，管理 heap 的可用空間 |
| [Array](../12/Array.jack) | `new`、`dispose` | 使用連續的記憶體字組，以基底位址加索引存取 |
| [Math](../12/Math.jack) | `multiply`、`divide`、`sqrt` | 使用加減法、位元邏輯及迴圈實現複雜數學 |
| [String](../12/String.jack) | `new`、`appendChar`、`intValue` | 管理字元陣列、長度與數字轉換 |
| [Screen](../12/Screen.jack) | `drawPixel`、`drawLine`、`drawRectangle` | 修改映射在記憶體中的像素位元 |
| [Output](../12/Output.jack) | `printChar`、`printInt`、`printString` | 將字元點陣寫入螢幕記憶體 |
| [Keyboard](../12/Keyboard.jack) | `keyPressed`、`readChar`、`readLine` | 讀取鍵盤映射位址，透過輪詢取得按鍵 |
| [Sys](../12/Sys.jack) | `init`、`halt`、`wait`、`error` | 初始化系統、呼叫主程式、提供停止與錯誤處理 |

```mermaid
flowchart TD
    APP[Jack application] --> API[Jack OS API]
    API --> MATH[Math / String / Array]
    API --> MEM[Memory]
    API --> OUT[Output / Screen]
    API --> KEY[Keyboard]
    MATH --> MEM
    OUT --> HW[Hack memory-mapped I/O]
    KEY --> HW
    MEM --> RAM[RAM / Heap]
```

系統啟動時，VM bootstrap 通常先設定 `SP=256`，呼叫 `Sys.init`；完整 OS 初始化服務後，再呼叫 `Main.main`。主程式結束後由 `Sys.halt` 停止正常的執行流程。以上為第13週研究的標準架構；`12/` 中的 OS 原始碼含未完成的模板，不代表已自行完成全部函式。

#### 1.3 Compiler 測試紀錄

| 測試專案 | Jack 檔案數 | 原作業編譯紀錄 |
| --- | ---: | --- |
| [Average](../11/Average/) | 1 | PASS |
| [ComplexArrays](../11/ComplexArrays/) | 1 | PASS |
| [ConvertToBin](../11/ConvertToBin/) | 1 | PASS |
| [Pong](../11/Pong/) | 4 | PASS |
| [Seven](../11/Seven/) | 1 | PASS |
| [Square](../11/Square/) | 3 | PASS |
| 合計 | 11 | 11/11 PASS |

原作業測試指令（於 `week12/` 執行）：

```bash
python TestCompiler.py ../11
```

編譯成功代表編譯器能產生 VM 檔案，並不等同於程式語意正確、通過官方所有測試或整套 OS 可以執行。

### 2. VM：Virtual Machine（虛擬機器）

**對應作業：[第11週 VM Translator](../week11/README.md)、[第10週 Assembler](../week10/README.md)**

VM 是高階語言與實際機器之間的中間層。第11週我使用 JavaScript（Node.js）實作 VM Translator，學習堆疊運算、記憶體區段、流程控制以及函式呼叫。

例如 [SimpleAdd.vm](../week11/examples/SimpleAdd.vm)：

```vm
push constant 7
push constant 8
add
```

這三個指令會依序將 7 和 8 放入 Stack，再將兩個數值相加，預期結果為 15。

VM Translator 將 `.vm` 轉成 `.asm`，再透過第10週使用 Python 實作的 Assembler，將 Hack 組合語言轉換成 16 位元的 `.hack` 機器碼。組譯器也負責解析 A 指令、C 指令、標籤與變數。

```text
Jack (.jack)
    ↓ Jack Compiler
VM Code (.vm)
    ↓ VM Translator
Hack Assembly (.asm)
    ↓ Assembler
Machine Code (.hack)
```

我了解到 VM Translator 並不是直接執行 VM 指令的 VM Emulator，而是負責轉換指令的工具。這一層讓高階語言與特定硬體架構之間有更清楚的分工。

#### 2.1 Stack 與記憶體區段

VM 採用堆疊式架構。`SP` 存在 RAM[0]，指向下一個可用的堆疊位置。`push` 將資料放入堆疊後增加 SP；`pop` 則先減少 SP 再取出資料。

假設 `SP=256`：

| 執行指令 | Stack（由底至頂） | SP |
| --- | --- | ---: |
| 初始狀態 | 空 | 256 |
| `push constant 7` | 7 | 257 |
| `push constant 8` | 7, 8 | 258 |
| `add` | 15 | 257 |

| Segment | Hack 實現方式 |
| --- | --- |
| constant | 直接使用常數，無實際儲存區，不能 pop |
| local | RAM[LCL + i]，LCL 存在 RAM[1] |
| argument | RAM[ARG + i]，ARG 存在 RAM[2] |
| this | RAM[THIS + i]，THIS 存在 RAM[3] |
| that | RAM[THAT + i]，THAT 存在 RAM[4] |
| pointer | RAM[3] 或 RAM[4]，對應 THIS、THAT |
| temp | RAM[5+i]，i 為 0–7 |
| static | 以檔名及索引區分符號，例如 `Main.0`，由 Assembler 配置位址 |

#### 2.2 VM Translator 如何翻譯指令

[VMTranslator.js](../week11/VMTranslator.js) 支援算術邏輯、記憶體存取、流程控制、函式呼叫及多檔案轉譯。第11週的程式也處理有號數比較，避免單純相減時因 16 位元溢位而判斷錯誤。

| 指令類型 | 代表指令 | 主要功能 |
| --- | --- | --- |
| Arithmetic | `add`, `sub`, `neg` | 整數算術 |
| Logical | `and`, `or`, `not` | 位元邏輯 |
| Comparison | `eq`, `gt`, `lt` | 比較，真為 -1、假為 0 |
| Memory access | `push`, `pop` | 存取資料 |
| Program flow | `label`, `goto`, `if-goto` | 跳躍與條件控制 |
| Function | `function`, `call`, `return` | 建立函式、呼叫與返回 |

函式呼叫的標準流程：先將返回位址與 LCL、ARG、THIS、THAT 推入堆疊；設定 `ARG = SP - 5 - nArgs`，設定 `LCL = SP`，跳至目標函式。返回時把結果寫到原引數位置、更新 SP、恢復呼叫端的指標與返回位址。這讓程式能支援巢狀呼叫與遞迴。

```bash
# 在 week11/ 中執行
node VMTranslator.js examples/SimpleAdd.vm
node VMTranslator.js examples/SysDemo
python tests/test_vmtranslator.py
```

#### 2.3 Assembler：從 Assembly 到機器碼

第10週的 [assembler.py](../week10/assembler.py) 採用 two-pass assembly：第一次掃描建立標籤的 ROM 位址，第二次解析指令、預定義符號及變數；新變數自 RAM[16] 起配置。

Hack 有兩類指令：

```text
A-instruction: 0 vvvvvvvvvvvvvvv
C-instruction: 111 a cccccc ddd jjj
```

| 欄位 | 意義 |
| --- | --- |
| `a` | ALU 第二個輸入選擇 A 或 M（RAM[A]） |
| `cccccc` | ALU 的六個控制位元 |
| `ddd` | 選擇是否寫入 A、D、M |
| `jjj` | 選擇跳躍條件 |

例如 `@7` 的二進位為 `0000000000000111`，`D=A` 為 `1110110000010000`，`M=D+M` 為 `1111000010001000`。

```bash
# 在 week10/ 中執行
python assembler.py Add.asm
python assembler.py Sum.asm
```

Assembler 負責轉換符號表示，而 CPU 只需執行數值化後的機器指令。

### 3. Machine：Real CPU + Memory + Disk + I/O（實體電腦）

**對應作業：[第4章 Machine Language](../04/)、[第6週 HackCPU 電路圖](../week06/)、[第5章 Computer Architecture](../05/)**

| 元件 | 功能 | Hack 架構 |
| --- | --- | --- |
| CPU | 解讀並執行機器指令 | 16 位元 Hack CPU |
| Memory | 儲存指令與執行資料 | ROM32K、RAM16K |
| Disk | 長期儲存程式與資料 | 無獨立磁碟系統 |
| I/O | 與外部設備交換資料 | Screen、Keyboard |

```mermaid
flowchart TD
    ROM["ROM32K：程式指令"] --> CPU["CPU"]
    CPU -->|"PC：指令位址"| ROM
    CPU <-->|"資料讀寫"| MEM["Memory"]
    MEM <-->|"0–16383"| RAM["RAM16K"]
    MEM <-->|"16384–24575"| SCREEN["Screen"]
    KEY["Keyboard"] -->|"24576"| MEM
```

在 Hack 電腦中，CPU 透過 PC 指定 ROM 中的指令位址，再解讀指令、控制 ALU、讀寫 RAM 或進行跳躍。螢幕和鍵盤使用記憶體映射 I/O，使程式能透過記憶體位址操作輸入輸出設備。

透過 [CPU.hdl](../05/CPU.hdl)、[Memory.hdl](../05/Memory.hdl) 和 [Computer.hdl](../05/Computer.hdl)，我學習了 CPU、記憶體與 I/O 之間的連接方式，也了解到機器指令如何控制硬體。

![第6週 HackCPU 電路圖](../week06/images/%20HackCPU%20%E7%9A%84%E9%9B%BB%E8%B7%AF%E5%9C%96.jpg)

#### 3.1 CPU 的資料路徑與控制路徑

根據 [CPU.hdl](../05/CPU.hdl)，CPU 內含 A Register、D Register、ALU、PC 和控制電路：

```mermaid
flowchart LR
    INS[Instruction 16 bits] --> DEC[Control logic]
    INS --> AREG[A Register]
    DEC --> AREG
    AREG --> SEL[Mux16：A or M]
    INM[inM：RAM data] --> SEL
    DREG[D Register] --> ALU[ALU]
    SEL --> ALU
    DEC --> ALU
    ALU --> DREG
    ALU --> AREG
    ALU --> OUT[outM]
    ALU --> JUMP[Jump control：zr / ng]
    DEC --> JUMP
    AREG --> PC[PC]
    JUMP --> PC
    PC --> ROM[ROM32K]
    ROM --> INS
```

- A 指令：最高位元為 0，將常數或位址載入 A Register。
- C 指令：控制 ALU 的輸入、運算模式與輸出位置，並根據跳躍條件更新 PC。
- `addressM`：A Register 的低 15 位元，指出外部資料記憶體的位址。
- `outM`：ALU 輸出資料；`writeM=1` 時，Memory 在時序更新時寫入指定位置。
- `zr`、`ng`：ALU 的零值及負數旗標，與 jump bits 一起決定是否跳躍。
- `reset=1`：令 PC 回到 0。

CPU 的取指、解碼與執行可用以下邏輯理解：PC 指向 ROM，ROM 輸出指令，CPU 解讀位元並控制 ALU，更新暫存器或記憶體，再讓 PC 遞增或跳到指定位置。Hack 的設計並非把這些步驟各自拆成獨立的多週期階段。

#### 3.2 Computer.hdl：組合整台電腦

以下為 [Computer.hdl](../05/Computer.hdl) 的核心結構（排版簡化）：

```hdl
CHIP Computer {
    IN reset;
    PARTS:
    ROM32K(address=pc, out=instruction);
    CPU(inM=inM, instruction=instruction, reset=reset,
        outM=outM, writeM=writeM, addressM=addressM, pc=pc);
    Memory(in=outM, load=writeM, address=addressM, out=inM);
}
```

ROM 保存機器指令，CPU 執行指令，Memory 提供資料與 I/O。一般實體電腦還有 SSD 或 HDD 等非揮發性儲存設備，程式通常由儲存設備載入記憶體後執行。Hack 在教學模型中使用 ROM 存放指令，不包含獨立磁碟、磁碟控制器或檔案系統。

#### 3.3 Memory Map 與 I/O

| 位址（十進位） | 用途 |
| --- | --- |
| 0–15 | VM 指標、預定義暫存區 |
| 16–255 | Static 及其他慣用保留區 |
| 256–2047 | VM Stack 慣用範圍 |
| 2048–16383 | Heap 慣用範圍 |
| 16384–24575 | Screen：8192 個 16 位元字組 |
| 24576 | Keyboard：按鍵狀態 |
| 24577–32767 | Hack 規格未定義的有效用途，不應存取 |

Hack 螢幕為 512 × 256 像素，每個 16 位元字組控制 16 個水平像素，因此每列使用 32 個字組。像素 `(x, y)` 的位置：

```text
address = 16384 + y * 32 + floor(x / 16)
bit = x mod 16
```

例如 `(20,2)` 對應位址 16449 的第 4 位元（從 0 開始）。修改該位元即可變更對應像素。

#### 3.4 第5週 Machine Language 實作

- [Mult.asm](../04/mult/mult.asm)：將 RAM[0] 與 RAM[1] 的數值相乘，結果放入 RAM[2]。程式透過 counter 重複執行 `M=D+M` 和 `M=M-1`；這說明沒有硬體乘法指令也能用軟體迴圈實現乘法。此範例適用於作業的非負數輸入條件及 16 位元結果範圍。
- [Fill.asm](../04/fill/Fill.asm)：輪詢 `KBD`，有按鍵則使用 `-1`（全部位元為 1）填滿螢幕，無按鍵則使用 0 清空螢幕。程式逐一寫入 `SCREEN` 至鍵盤位址之前的字組。

這兩個作業使我了解高階程式的乘法、迴圈、條件判斷，以及鍵盤與螢幕操作，最後都可以用機器指令和記憶體讀寫完成。

### 4. Register + Memory + ALU（暫存器、記憶體與算術邏輯單元）

**對應作業：[第2章 Boolean Arithmetic](../02/)、[第3章 Sequential Logic](../03/)**

- **Register：** 暫時儲存資料。Hack 的 A Register 可儲存數值或位址，D Register 用於儲存運算資料。
- **Memory：** 由儲存元件逐層組合，形成較大的 RAM。
- **ALU：** 接收兩組 16 位元資料，根據控制訊號進行加法、AND、反相等運算，並輸出結果及 `zr`（零）、`ng`（負數）狀態。
- **PC：** Program Counter，負責記錄指令位址，控制程式依序執行或跳躍。

記憶體的組成方式：

```text
D Flip-Flop (DFF)
    ↓
Bit (1 bit)
    ↓
Register (16 bits)
    ↓
RAM8 → RAM64 → RAM512 → RAM4K → RAM16K
```

在 [ALU.hdl](../02/ALU.hdl) 中，透過 Mux16、Not16、And16、Add16 等元件組合出 ALU。這讓我理解 CPU 的運算並不是憑空產生，而是由多個簡單電路互相配合完成。

#### 4.1 Combinational Logic 與 Sequential Logic

| 類型 | 特徵 | 元件 |
| --- | --- | --- |
| 組合邏輯 | 輸出由當前輸入決定 | AND、Mux、Adder、ALU |
| 循序邏輯 | 具有狀態，受時脈更新影響 | DFF、Bit、Register、RAM、PC |

[Bit.hdl](../03/a/Bit.hdl) 的實作：

```hdl
CHIP Bit {
    IN in, load;
    OUT out;
    PARTS:
    Mux(a=feedback, b=in, sel=load, out=next);
    DFF(in=next, out=out, out=feedback);
}
```

`load=0` 時透過 feedback 保持原本狀態，`load=1` 時將新的輸入在下一時間步儲存。DFF 是本課程 HDL 提供的基本時序元件。

#### 4.2 Register 與 RAM 的階層

| 元件 | 組成 | 容量（16 位元字組） | 位址位元數 |
| --- | --- | ---: | ---: |
| Register | 16 個 Bit | 1 | 0 |
| [RAM8](../03/a/RAM8.hdl) | 8 個 Register | 8 | 3 |
| [RAM64](../03/a/RAM64.hdl) | 8 個 RAM8 | 64 | 6 |
| [RAM512](../03/b/RAM512.hdl) | 8 個 RAM64 | 512 | 9 |
| [RAM4K](../03/b/RAM4K.hdl) | 8 個 RAM512 | 4096 | 12 |
| [RAM16K](../03/b/RAM16K.hdl) | 4 個 RAM4K | 16384 | 14 |

以 RAM8 為例，`DMux8Way` 依照三個位址位元把 load 訊號送到指定 Register，`Mux8Way16` 則選擇該位址的輸出。這種階層式組合使記憶體得以擴充。

```mermaid
flowchart LR
    L[load] --> D[DMux8Way]
    A[address 3 bits] --> D
    D --> R0[Register 0]
    D --> RX[Register 1–6]
    D --> R7[Register 7]
    IN[in 16 bits] --> R0
    IN --> RX
    IN --> R7
    R0 --> M[Mux8Way16]
    RX --> M
    R7 --> M
    A --> M
    M --> O[out 16 bits]
```

PC 的更新優先順序為 reset > load > inc > hold；第4週不要求實作 PC，而 `03/a/PC.hdl` 仍是空白模板，故此處說明功能，不列為完成成果。

#### 4.3 ALU 的六個控制訊號

| 控制位元 | 值為 1 時的操作 |
| --- | --- |
| zx | x 設為 0 |
| nx | 對處理後的 x 逐位元反相 |
| zy | y 設為 0 |
| ny | 對處理後的 y 逐位元反相 |
| f | x+y；若為 0 則 x AND y |
| no | 對結果逐位元反相 |

| 功能 | zx | nx | zy | ny | f | no |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 1 | 0 | 1 | 0 | 1 | 0 |
| x | 0 | 0 | 1 | 1 | 0 | 0 |
| x+y | 0 | 0 | 0 | 0 | 1 | 0 |
| x-y | 0 | 1 | 0 | 0 | 1 | 1 |
| x AND y | 0 | 0 | 0 | 0 | 0 | 0 |
| x OR y | 0 | 1 | 0 | 1 | 0 | 1 |
| NOT x | 0 | 0 | 1 | 1 | 0 | 1 |

[ALU.hdl](../02/ALU.hdl) 先利用 Mux16 和 Not16 處理 x、y，再平行計算 AND 與加法，透過 Mux16 選擇結果，最後決定是否反相。`ng` 取結果最高位元，`zr` 由兩組 Or8Way、Or 與 Not 判斷結果是否全為零。

```mermaid
flowchart TD
    X[x 16 bits] --> XZ[Mux16：zx]
    XZ --> XN[Not16 / Mux16：nx]
    Y[y 16 bits] --> YZ[Mux16：zy]
    YZ --> YN[Not16 / Mux16：ny]
    XN --> ADD[Add16]
    YN --> ADD
    XN --> AND[And16]
    YN --> AND
    ADD --> F[Mux16：f]
    AND --> F
    F --> N[Not16 / Mux16：no]
    N --> O[out 16 bits]
    O --> Z[Or8Way / Or / Not：zr]
    O --> G[bit 15：ng]
```

#### 4.4 從半加器到 16 位元加法器

[HalfAdder.hdl](../02/HalfAdder.hdl) 以 XOR 計算 sum、AND 計算 carry。

| a | b | sum | carry |
| ---: | ---: | ---: | ---: |
| 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 |

[FullAdder.hdl](../02/FullAdder.hdl) 由兩個 HalfAdder 和一個 OR 組成，能同時處理 a、b 與前一位進位 c：

```hdl
HalfAdder(a=a, b=b, sum=s1, carry=c1);
HalfAdder(a=s1, b=c, sum=sum, carry=c2);
Or(a=c1, b=c2, out=carry);
```

[Add16.hdl](../02/Add16.hdl) 則以最低位的 HalfAdder 加上 15 個 FullAdder 串接進位。最高位進位被捨棄，因此結果為模 65536 的 16 位元值；Hack 使用二補數表示有號整數，範圍為 -32768 至 32767。ALU 的 zr、ng 不是獨立的溢位旗標。

### 5. Gates（邏輯閘）

**對應作業：[第1章 Boolean Logic](../01/)、[第8週 EDA 報告](../week08/README.md)**

邏輯閘是數位電路最基本的組成元件，利用 0 和 1 進行邏輯運算。

| 邏輯閘 | 功能 |
| --- | --- |
| NAND | 兩個輸入皆為 1 時，輸出 0 |
| AND | 兩個輸入皆為 1 時，輸出 1 |
| OR | 至少一個輸入為 1 時，輸出 1 |
| NOT | 將輸入反相 |
| XOR | 兩個輸入不同時，輸出 1 |

例如第1章的 [And.hdl](../01/And.hdl)：

```hdl
CHIP And {
    IN a, b;
    OUT out;

    PARTS:
    Nand(a=a, b=b, out=nandOut);
    Not(in=nandOut, out=out);
}
```

NAND 是萬用邏輯閘，可以透過不同組合建立其他基本邏輯閘，進一步組成 Mux、DMux、HalfAdder、FullAdder 和 ALU。配合 DFF 等時序元件，就能建立具有儲存功能的電路。

第8週的 EDA 作業也讓我了解到，除了使用 HDL 描述電路，硬體設計還需要功能模擬、邏輯合成、FPGA 技術映射、佈局、繞線與時序分析。

#### 5.1 基本邏輯閘真值表

| a | b | NAND | AND | OR | XOR | NOT a |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 0 | 1 | 0 | 0 | 0 | 1 |
| 0 | 1 | 1 | 0 | 1 | 1 | 1 |
| 1 | 0 | 1 | 0 | 1 | 1 | 0 |
| 1 | 1 | 0 | 1 | 1 | 0 | 0 |

用 NAND 可以建立其他基本邏輯：

```text
NOT(a)    = NAND(a, a)
AND(a,b)  = NOT(NAND(a,b))
OR(a,b)   = NAND(NOT(a), NOT(b))
XOR(a,b)  = NAND(NAND(a,t), NAND(b,t))，t = NAND(a,b)
```

[Mux.hdl](../01/Mux.hdl) 以 `sel` 選擇輸入：`sel=0` 時輸出 a；`sel=1` 時輸出 b。其布林式為 `out = (a AND NOT sel) OR (b AND sel)`。[DMux.hdl](../01/DMux.hdl) 則根據 sel 將單一輸入分配到兩個輸出。兩者都是 CPU 控制與 RAM 讀寫的重要元件。

```mermaid
flowchart TD
    NAND[NAND] --> BASIC[NOT / AND / OR / XOR]
    BASIC --> MUX[Mux / DMux]
    BASIC --> HA[HalfAdder]
    HA --> FA[FullAdder]
    FA --> ADD[Add16]
    MUX --> ALU[ALU]
    ADD --> ALU
    DFF[DFF：時序基本元件] --> BIT[Bit]
    MUX --> BIT
    BIT --> REG[Register]
    REG --> RAM[RAM]
    MUX --> RAM
    ALU --> CPU[CPU]
    REG --> CPU
    CPU --> COMP[Computer]
    RAM --> COMP
```

#### 5.2 EDA：從 HDL 到實際硬體設計

第8週使用 veryl2chip 和 nand2tetris HDL 模擬器，了解電路的功能驗證與 FPGA 設計流程。

```mermaid
flowchart LR
    HDL[HDL] --> SIM[功能模擬]
    SIM --> SYN[邏輯合成]
    SYN --> MAP[FPGA 技術映射]
    MAP --> P[Placement]
    P --> R[Routing]
    R --> STA[Timing / STA]
```

![第8週 AND 邏輯閘測試](../week08/images/and-test.png)

![第8週 AND 電路圖](../week08/images/and-circuit.png)

![Blinky 波形](../week08/images/blinky-waveform.png)

![FPGA LUT4 技術映射](../week08/images/lut4-techmap.png)

![FPGA 靜態時序分析](../week08/images/fpga-timing.png)

第8週報告記錄 AND 四組輸入皆符合真值表，Blinky 測試顯示 PASS，並觀察到 FPGA 的關鍵路徑延遲 29.68 ns。這是該次工具及範例設定下的分析值，並不代表所有 FPGA 的效能。

這也讓我了解 Compiler 與邏輯合成工具的差異：Compiler 將軟體程式轉成可執行指令；EDA synthesis 則將 HDL 描述轉成硬體邏輯網路。HDL 不是由 CPU 逐行執行的普通程式。

## 三、實際範例：從 Jack 程式到邏輯閘

以第11章的 [Seven 範例](../11/Seven/) 為例。

### Jack 原始程式

```jack
class Main {
    function void main() {
        do Output.printInt(1 + (2 * 3));
        return;
    }
}
```

### 編譯後的 VM Code

以下為作業資料中的 [Main.vm](../11/Seven/Main.vm)：

```vm
function Main.main 0
push constant 1
push constant 2
push constant 3
call Math.multiply 2
add
call Output.printInt 1
pop temp 0
push constant 0
return
```

### 完整執行過程

1. Jack Compiler 將原始程式編譯成 VM Code，乘法轉成 `Math.multiply` 的函式呼叫。
2. VM Translator 將 VM 指令轉為 Hack Assembly，Assembler 再產生二進位機器碼。
3. Hack CPU 讀取並執行機器指令，利用 Register 和 RAM 儲存資料。
4. ALU 透過加法與邏輯運算配合 OS 的乘法演算法，完成 `1 + (2 * 3)`。
5. ALU 和相關控制電路的基本運算由 Gates 實現。
6. 在可用的 Jack OS 支援下，`Output.printInt` 將結果寫入螢幕映射記憶體，預期顯示 `7`。

這個範例讓我了解，即使只有一行簡單的程式，也需要編譯器、虛擬機、組譯器、CPU、記憶體、ALU、邏輯閘與 OS 函式共同配合。

### 3.1 Seven 的運算與函式呼叫

以下只展示各 VM 指令完成後的邏輯堆疊，不包含函式呼叫期間暫存的 frame 資料：

| VM 指令 | 邏輯 Stack（底至頂） | 說明 |
| --- | --- | --- |
| `push constant 1` | 1 | 保留外層加法的第一個值 |
| `push constant 2` | 1, 2 | 乘法的第一個引數 |
| `push constant 3` | 1, 2, 3 | 乘法的第二個引數 |
| `call Math.multiply 2` | 1, 6 | OS 乘法函式返回 6 |
| `add` | 7 | ALU 相關指令完成 1+6 |
| `call Output.printInt 1` | 0（void 回傳的佔位值） | OS 將數字轉成螢幕點陣 |
| `pop temp 0` | 空 | 丟棄 do 呼叫的回傳值 |
| `push constant 0`、`return` | 回到呼叫端 | 完成 Main.main |

此範例假設完整可用的 Jack OS，原始碼中的 OS 模板本身不足以完成 Seven 的整合執行。

### 3.2 從 VM 到 Machine Code：逐條追蹤 SimpleAdd

為了更清楚看到實際機器指令，使用第11週的簡單加法範例 [SimpleAdd.asm](../week11/examples/SimpleAdd.asm)。以下是原始 ASM，右欄根據第10週 Assembler 的指令編碼規則轉換：

| Hack Assembly | 16-bit Machine Code | 操作 |
| --- | --- | --- |
| `@7` | `0000000000000111` | A=7 |
| `D=A` | `1110110000010000` | D=A=7 |
| `@SP` | `0000000000000000` | A=SP 的位址 0 |
| `A=M` | `1111110000100000` | A=RAM[0]=256 |
| `M=D` | `1110001100001000` | RAM[256]=7 |
| `@SP` | `0000000000000000` | A=0 |
| `M=M+1` | `1111110111001000` | SP=257 |
| `@8` | `0000000000001000` | A=8 |
| `D=A` | `1110110000010000` | D=A=8 |
| `@SP` | `0000000000000000` | A=0 |
| `A=M` | `1111110000100000` | A=RAM[0]=257 |
| `M=D` | `1110001100001000` | RAM[257]=8 |
| `@SP` | `0000000000000000` | A=0 |
| `M=M+1` | `1111110111001000` | SP=258 |
| `@SP` | `0000000000000000` | A=0 |
| `AM=M-1` | `1111110010101000` | SP=257，A=257 |
| `D=M` | `1111110000010000` | D=RAM[257]=8 |
| `A=A-1` | `1110110010100000` | A=256 |
| `M=D+M` | `1111000010001000` | RAM[256]=8+7=15 |

上表的 SP 及 RAM 狀態以初始 SP=256 為前提。最後 `SP=257`，RAM[256]=15；RAM[257] 原值即使仍存在，也已不在有效堆疊內。這份機器碼是用上傳的 assembler 編碼函式重新產生，並非 CPU Emulator 的實測紀錄。

### 3.3 機器碼如何控制 Register 與 ALU

以最後一條 `M=D+M` 為例：

```text
111 | 1 | 000010 | 001 | 000
 C    a    comp    dest  jump
```

- `a=1`：選擇 M（RAM[A]）作為 ALU 的 y 輸入，x 來自 D Register。
- `comp=000010`：六個控制位元依序為 zx=0、nx=0、zy=0、ny=0、f=1、no=0，即 x+y。
- `dest=001`：將結果寫到 M，CPU 的 writeM 為 1。
- `jump=000`：不跳躍，PC 依序前進。

此時 D=8，A=256，RAM[256]=7。ALU 執行下列運算：

```text
  0000 0000 0000 1000  (8)
+ 0000 0000 0000 0111  (7)
---------------------
  0000 0000 0000 1111  (15)
```

為了理解進位，再以 Seven 的 1+6 為例，或使用 1+3 觀察連續進位：最低位 1+1 產生 sum=0、carry=1；下一位 0+1+1 再產生 carry=1；第三位得到 1，結果為 4。這正是 HalfAdder 與 FullAdder 組合後的運作方式。

```mermaid
flowchart TD
    A[VM add] --> B[Hack Assembly: M=D+M]
    B --> C[1111000010001000]
    C --> D[CPU decode]
    D --> E[ALU x=D, y=RAM A]
    E --> F[Add16]
    F --> G[HalfAdder / FullAdder]
    G --> H[XOR / AND / OR]
    H --> I[NAND-based logic]
    E --> J[writeM=1：更新 RAM]
```

這個例子將整條 Compiler → VM → Machine → Register/ALU → Gates 的關係具體連接起來。從高階語言看到的是 `+`，在 VM 是 `add`，在 CPU 是位元控制指令，在電路中則由加法器與基本邏輯閘完成。

### 3.4 如何自己驗證整條流程

| 層級 | 可使用的工具或檔案 | 驗證重點 |
| --- | --- | --- |
| Gates | HDL Simulator、`.tst`、`.cmp` | 真值表是否符合規格 |
| Register / RAM / ALU | HDL Simulator、時序測試 | load、位址、時脈與輸出結果 |
| Machine | Hardware Simulator、CPU Emulator | CPU 指令、RAM 狀態、Screen / Keyboard |
| Assembler | [assembler.py](../week10/assembler.py)、官方 Assembler | 機器碼是否一致 |
| VM | [test_vmtranslator.py](../week11/tests/test_vmtranslator.py)、VM Emulator / CPU Emulator | Stack、分支、函式呼叫及返回 |
| Compiler | [TestCompiler.py](../week12/TestCompiler.py)、VM Emulator | 編譯是否成功、執行語意是否正確 |
| OS | [12/ 測試資料](../12/) | 各模組測試與完整應用程式整合 |

如要驗證 Seven，應使用完整可用的 OS（或 VM Emulator 的內建 OS）測試 VM 程式；若要在 Hack CPU 上執行，則需完整 OS 的 VM 檔案一起轉譯，再組譯為 `.hack` 載入執行。不能只轉譯 `Main.vm` 就視為已完成整合。

## 四、歷週作業與學習成果

| 週次 | 學習內容 | 作業連結 |
| --- | --- | --- |
| 第3週 | 基本邏輯閘、加法器與 ALU | [01](../01/)、[02](../02/) |
| 第4週 | Bit、Register、RAM（作業不含 PC） | [03](../03/) |
| 第5週 | Hack 機器語言 | [04](../04/) |
| 第6週 | HackCPU 電路圖 | [week06](../week06/) |
| 第7週 | CPU、Memory、Computer | [05](../05/) |
| 第8週 | EDA 與 FPGA 設計流程 | [week08](../week08/) |
| 第9週 | 每週作業檢驗 | [week09](../week09/) |
| 第10週 | Python Assembler | [week10](../week10/) |
| 第11週 | JavaScript VM Translator | [week11](../week11/) |
| 第12週 | Python Jack Compiler | [week12](../week12/) |
| 第13週 | Jack OS 八大模組 | [week13](../week13/) |
| 第14週 | 整合軟硬體架構 | 本篇 README |

### 4.1 本學期作業檔案與章節的對應

| Project | 內容 | 作業或教材 |
| --- | --- | --- |
| 01 | Boolean Logic | [邏輯閘 HDL](../01/) |
| 02 | Boolean Arithmetic | [ALU 與加法器](../02/) |
| 03 | Sequential Logic | [記憶體階層](../03/) |
| 04 | Machine Language | [Mult / Fill](../04/) |
| 05 | Computer Architecture | [CPU / Memory / Computer](../05/) |
| 06 | Assembler | [測試教材](../06/)、[實作](../week10/) |
| 07 | VM I：Stack Arithmetic | [測試教材](../07/)、[實作](../week11/) |
| 08 | VM II：Program Control | [測試教材](../08/)、[實作](../week11/) |
| 09 | High-Level Language | [Jack 範例教材](../09/) |
| 10 | Compiler I：Syntax Analysis | [語法分析教材](../10/) |
| 11 | Compiler II：Code Generation | [測試教材](../11/)、[實作](../week12/) |
| 12 | Operating System | [OS 模板與測試教材](../12/)、[研究報告](../week13/) |

章節 09、10 為專案中的教材與範例，不另外宣稱已完成該章的獨立實作。

## 五、學習心得與總結

在修這門課之前，我對電腦的理解主要是如何使用程式語言撰寫程式，對於程式背後的硬體運作並不熟悉。經過這學期從 NAND 邏輯閘一路學到 Compiler 和 OS，我才了解到電腦的各個層級其實都有密切的關係。

我認為最重要的概念是抽象化與模組化。每一層都可以利用下一層提供的功能來建立更複雜的系統。例如 ALU 利用邏輯閘和加法器完成運算，CPU 利用 ALU 與 Register 執行指令，而 Compiler 和 OS 則讓我們不需要直接控制每個硬體元件就能撰寫程式。

另外，從編譯器測試與 EDA 作業中，我也了解到程式可以編譯成功，不代表實際執行一定正確；電路設計除了功能正確，也需要考慮訊號傳遞和時序。因此，測試與驗證也是計算機系統設計中很重要的一部分。

這門課讓我不再只把 CPU 或編譯器當作一個黑盒子，而是能理解程式從高階語言轉換為機器指令，再由底層邏輯電路執行的完整過程。這些觀念對未來學習作業系統、程式語言及其他資訊工程相關課程都有幫助。

**從 Gates 建立 Computer，再從 Compiler 追蹤回 Gates，讓我了解軟體與硬體如何共同組成一個完整的電腦系統。**

### 5.1 我從這五個層級分別學到什麼？

| 層級 | 我的學習收穫 |
| --- | --- |
| OS + Compiler | 理解如何將原始程式的語法、變數與函式轉成 VM 指令，以及如何以 API 封裝系統服務。 |
| VM | 理解堆疊、記憶體區段、函式 frame 與流程控制如何映射至組合語言。 |
| Machine | 理解機器指令中的位元如何控制 CPU、RAM、PC 與記憶體映射 I/O。 |
| Register + Memory + ALU | 理解時脈、load、位址選擇、16 位元運算及狀態旗標如何構成 CPU 的資料路徑。 |
| Gates | 理解布林代數、NAND 的通用性、Mux 與加法器如何組合出更複雜的電路。 |

### 5.2 未來可以繼續加強的方向

我希望能進一步驗證 Compiler 產生的 VM 程式是否能正確執行，並完整測試 VM Translator 的官方測試案例，了解發生錯誤時該從哪一層開始除錯。此外，若能完成 Jack OS 的各個模組並進行整合測試，就可以把目前理解的整條流程真正串接起來。

## 六、參考資料

- [本課程 GitHub 首頁](../README.md)
- [Nand2Tetris 官方網站](https://www.nand2tetris.org/)
- [第8週 EDA 報告及操作截圖](../week08/README.md)
- [第9週每週檢驗表](../week09/README.md)
- [第10週 Assembler](../week10/README.md)
- [第11週 VM Translator](../week11/README.md)
- [第12週 Jack Compiler](../week12/README.md)
- [第13週 Jack OS](../week13/README.md)

---

**第14週 Issue #21 — 課程總結：從 Compiler 到 Gates。**
