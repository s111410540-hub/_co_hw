# hw 12 OS
本章的要求是使用`.jack`來撰寫一個Jack OS
但是由於Hack本身硬體的限制(ex.沒有浮點數運算或著乘除法器)
再加上這是個單工OS，所以只能做最精簡的OS

作業系統本身最重要的價值是 **抽象化**
> 向下隱藏硬體的瑣碎與限制，向上提供統一、安全且易用的抽象介面

這點Jack OS 還是能做到的

## 模組架構
以下會根據系統的架構，從底層開始講，由下往上去說明整個Jack OS

![image](12\image.png)


### 記憶體分配
| 位址範圍（十進位） | 區段名稱 | 大小（16-bit words） | 用途與負責模組 |
| --- | --- | --- | --- |
| `0 – 15` | 虛擬暫存器（R0–R15） | 16 | VM 指標（SP, LCL, ARG, THIS, THAT）與暫存 |
| `16 – 255` | 靜態變數區（Static） | 240 | 所有類別的 `static` 變數 |
| `256 – 2047` | 堆疊區（Stack） | 1,792 | 函式呼叫堆疊、區域變數與運算元堆疊 |
| `2048 – 16383` | 堆積區（Heap） | 14,336 | 物件與陣列的動態配置，由 `Memory` 管理 |
| `16384 – 24575` | 螢幕記憶體映射（Screen MMIO） | 8,192 | 512×256 黑白像素緩衝區，由 `Screen` 與 `Output` 操作 |
| `24576` | 鍵盤記憶體映射（Keyboard MMIO） | 1 | 即時反映當前按下鍵碼，由 `Keyboard` 讀取 |

## Memory.jack
```
Memory
  ├── peek() / poke()      // 讀／寫Hack RAM（0–24576）
  ├── alloc()              // 從 free list 切出區塊
  └── deAlloc()            // 區塊還回 free list
```
`Memory` 提供兩個功能
- 直接讀寫實體 RAM 的能力(peek/ poke)
- 管理 Heap（2048–16383）的動態配置與回收(alloc/deAlloc)



### peek() / poke() 
由於jack 中沒有 pointer可以直接指向記憶體位址
因此必須用陣列存取 arr[i] 在 VM 層會編譯為存取 RAM[arr + i]的特性，將靜態陣列變數 memory 指向位址 0

```jack
let memory = 0;
// peek(address) => return memory[address];
// poke(address, value) => let memory[address] = value;
```
> 這讓高階語言得以直接操作任意 RAM 位址（包含 I/O 映射區）。
### 資料結構
Heap 採用空閒鏈結串列（Free List）管理
主要有兩個結構
- Free block (空閒區塊)
- Allocated block (已配置區塊)

每一個Free block包含:
```
word 0: FL_LENGTH — 區塊總長度（含 header 的 2 個 word）
word 1: FL_NEXT   — 指向下一個空閒區塊的指標（null 表示串列末尾）
word 2..size-1:   — 可用空間
```
每一個Allocated block 包含
```
word 0: ALLOC_SIZE — 區塊總長度（含 header 的 1 個 word）
word 1..size-1:    — 使用者可用空間
```
### alloc(size)
配置記憶體的流程是先利用`best_fit`遍歷整個`freeList`
尋找「可用空間 >= size 且尺寸最小」的空閒區塊
減少大區塊被過早切碎的機會。

找到區塊後會使用`do_alloc`從前端切出所需大小，將剩餘部分建立為新的空閒節點接回 free List

> [!Note] 
> 若剩餘空間不足以建立新節點，則直接將整塊分配出去，避免產生無法利用的極小碎片。

---

### deAlloc(object)
這部分負責回收與即時合併
- 讀取 object[-1] 得知釋放大小，並將指標退回區塊起點 object - 1。
- 透過 `find_prev_free` 依照記憶體位址由低到高的順序，找到應插入的位置。

若「前一個空閒區塊的尾端」剛好接上「剛釋放區塊的起點」
> prev_block + prev_block[FL_LENGTH] == object


會直接把長度加進前一個區塊
接著檢查「合併後的區塊尾端」是否剛好接上「下一個空閒區塊的起點」，若是則再次合併。

---
## Array.jack
```
Array
  ├── new()      ──→ Memory.alloc()
  └── dispose()  ──→ Memory.deAlloc()
```
`Array` 是建立在 `Memory` 之上的極簡封裝
- `Array.new(size)`：直接呼叫並回傳 `Memory.alloc(size)`
- `dispose()`：呼叫 `Memory.deAlloc(this)` 釋放自身空間。

>[!note]Jack 為 弱型別語言
`Array` 可以儲存任何 16-bit 的值(Ex.整數、字元、物件指標)
這與 C 語言的 void* 或 int* 類似，
讓 Array 成為 Jack 中最通用的資料結構。
---
## Math.jack
```
Math
  ├── multiply() / divide() / sqrt()
  ├── abs() / min() / max()
  └── powers_of_two --> Array
```
因為 Hack ALU 只支援加、減、AND、OR、NOT，所有進階數學運算皆透過位元演算法在軟體層實作

> 注意這裡的 時間複雜度($O$)皆與位元寬度 `w=16` 呈線性關係

### 2 的冪次 powers_of_two 
- `init()`先建立長度為 16 的陣列，存$2^0$~$2^{15}$
- `bit(x, n)` 利用`(x & powers_of_two[n]) != 0`在 $O(1)$ 檢查第 n 個位元

### 乘法 multiply(x, y)
模擬二進位直式乘法
- 迴圈跑 16 次（`j = 0..15`），若 `y` 的第 `j` 位為 1，就將 `shiftedX` 累加至 `sum`
每輪以 `shiftedX = shiftedX + shiftedX` 達成左移 1 位的效果。
 - 時間複雜度：$O(w)$，且自然相容二補數負數運算。

### 除法 divide(x, y)
使用遞迴倍增長除法
- 先記錄 `x` 與 `y` 的正負號並轉為絕對值。
  - 若 `y > x` 回傳 `0`；否則遞迴計算 `q = divide(x, 2 * y)`。
  - 根據 `x - (2 * q * y) < y` 決定商數為 `2 * q` 或 `2 * q + 1`，最後還原正負號。
  - 遞迴深度最多 16 層，時間複雜度 $O(w)$。

### 開根號 sqrt(x)
使用二進位逐位逼近
- 16-bit 正整數的平方根範圍在 $0 \sim 181$（最多 8 bits），因此從 $j = 7$ 往 $0$ 逐位測試：嘗試令 `approx = y + 2^j`，若 `approx^2 <= x` 且 `approx^2 > 0`（防止 16-bit 有號整數乘法溢位變成負數），就保留該位元。
  - 固定只需 8 次迭代，時間複雜度 $O(w/2)$。
- **其他函式**：`abs(x)`、`min(a, b)`、`max(a, b)`，以及額外提供的 `mod(x, y)`（利用 `x - (divide(x, y) * y)`）。

### 其他函式
`abs(x)`、`min(a, b)`、`max(a, b)`，以及額外提供的 `mod(x, y)`（利用 `x - (divide(x, y) * y)`）。



## String.jack
```
String
  ├── new()      ──→ Array.new() 或 Memory.alloc()
  ├── setInt()   ──→ Math.divide()
  ├── intValue() ──→ Math.multiply()
  ├── appendChar() / eraseLastChar() / charAt()
  └── dispose()  ──→ Memory.deAlloc()
```
`String` 物件內部維護三個欄位：`buffer`（字元陣列）、`buffer_len`（最大容量）、`str_len`（目前長度）。

- **基本操作**：
  - `new(maxLength)`：配置陣列空間（若傳入 `0`，解答防呆改配 `1` 避免空配置）。
  - `dispose()`：釋放底層 `buffer` 陣列。
  - `length()`、`charAt(j)`、`setCharAt(j, c)`、`appendChar(c)`、`eraseLastChar()`。
- **字串轉整數 `intValue()`**：
  - 檢查首字元是否為負號 `'-'`（ASCII 45）。
  - 逐一掃描數字字元（ASCII 48–57），透過 `int_val = (int_val * 10) + (c - 48)` 累加，遇到第一個非數字字元即停止並還原正負號。
- **整數轉字串 `setInt(number)`**：
  - 清空字串，若為負數先附加 `'-'` 並取正值。
  - 呼叫遞迴輔助函式 `do_set_int(number)`：不斷取 `q = number / 10` 與餘數 `mod = number - q * 10`，**先遞迴處理高位 `q`，返回時才附加低位字元 `mod + 48`**，藉此自然將數字由左至右正確寫入字串。
- **特殊控制碼常數**：`newLine()` (`128`)、`backSpace()` (`129`)、`doubleQuote()` (`34`)。



## Screen.jack
```
Screen
  ├── clearScreen() / setColor()
  ├── drawPixel()      ⇢ Screen MMIO
  │     └── Math.divide()  ← 算 word 位置與 bit 位置
  ├── drawLine()       ──→ drawPixel()、Math.abs() / min() / max()
  ├── drawRectangle()  ──→ drawLine()
  └── drawCircle()     ──→ Math.sqrt() / multiply()
```
這個程式負責2D 圖形繪圖驅動
Hack 螢幕解析度為 **512 × 256** 黑白像素
記憶體映射於 `RAM[16384..24575]`
（共 8,192 個 16-bit words，每一列佔 `512 / 16 = 32` words）。

- **狀態與清屏**：維護全域畫筆顏色 `cur_colour`（`true` 為黑、`false` 為白）；`clearScreen()` 將 8,192 個 words 全部填 `0`。
- **單像素繪製 `drawPixel(x, y)`**：
  - 計算對應的記憶體偏移：`address = (y * 32) + (x / 16)`。
  - 計算位元遮罩 `mask`，畫黑做位元 OR（`screen[address] | mask`），畫白做位元 AND NOT（`screen[address] & ~mask`）。
  - *參考解答特色*：解答中特別註解了硬體 MSB/LSB 像素排列方向，使用 `Math.two_to_the(15 - (x & 15))` 對應每個 word 內的像素位置。
- **直線繪製 `drawLine(x1, y1, x2, y2)`**：
  - 先確保 `x1 <= x2`（簡化方向判斷），並依線段類型分流：
    1. **垂直線（`dx == 0`）**：固定 `x`，逐列呼叫 `drawPixel`。
    2. **水平線（`dy == 0`）— Word-level 效能最佳化**：
       - 若起點與終點落在同一個 16-bit word，逐點繪製。
       - 若跨越多個 words，僅對**未對齊 16-bit 邊界的左端與右端**逐點繪製，中間完整的 16-pixel 區段直接一次寫入整個 word（`let screen[start_addr] = cur_colour`），速度最高可提升 16 倍。
    3. **斜線（`drawDiagonalLine`）— 整數增量演算法（Bresenham 概念）**：
       - 為了避開昂貴的浮點數與除法，維護誤差判別變數 `adyMinusbdx`（代表 $a \cdot |dy| - b \cdot dx$）：
         - 若小於 0，代表目前位置偏低/偏左，往 `x` 方向走一步並加上 $|dy|$；
         - 否則往 `y` 方向走一步（依 `y_incr` 為 `+1` 或 `-1`）並減去 `dx`。
       - 全程只用整數加減即可畫出平滑斜線。
- **實心矩形 `drawRectangle(x1, y1, x2, y2)`**：逐列呼叫已最佳化的 `drawHorizontalLine(x1, x2, y)`。
- **實心圓形 `drawCircle(cx, cy, r)`**：
  - 令 `dy` 從 `-r` 掃描至 `+r`，利用畢氏定理計算該列的半弦長 `dx = Math.sqrt(r*r - dy*dy)`，再呼叫 `drawHorizontalLine(cx - dx, cx + dx, cy + dy)` 填滿整個圓。

## Output.jack
```
Output
  ├── printChar()    ⇢ 寫入 Screen MMIO（16384–24575）
  ├── printString()  ──→ String.length() / charAt()
  ├── printInt()
  │     ├── String.new() / setInt()
  │     ├── printString()
  │     └── String.dispose()
  ├── println() / backSpace() / moveCursor()
  └── 字元映射表 ──→ Memory.alloc()

```
## Keyboard.jack
```
Keyboard
  ├── keyPressed()  ⇢ peek 24576（Keyboard MMIO）
  ├── readChar()
  │     ├── Output.printChar()   ← 回顯
  │     └── Output.backSpace()
  ├── readLine()
  │     ├── String.new() / appendChar() / eraseLastChar()
  │     └── Output.printString()
  └── readInt()
        ├── readLine()
        ├── String.intValue()
        └── String.dispose()
```
## Sys.jack
```
Sys.init()
  ├── Math.init()      ← 建立 powers_of_two 陣列
  ├── Output.init()    ← 初始化螢幕基底位址、游標、字元映射表
  ├── Screen.init()    ← 初始化繪圖顏色
  ├── Keyboard.init()  ← 初始化鍵盤記憶體位址
  ├── Memory.init()    ← 初始化 free list 記憶體配置器
  ├── Main.main()      ← 執行使用者主程式
  └── Sys.halt()       ← 使用者程式結束後中止         
```
```
Sys.error(code)
  ├── Output.printString("ERR")
  ├── Output.printInt(code)
  └── Sys.halt()
```
