## Google Docs Editors Help

[IMPORTHTML](https://support.google.com/docs/answer/3093339?hl=en)
Imports data from a table or list within an HTML page.  

`=IMPORTHTML("https://histock.tw/stock/rank.aspx?m=4&d=0&t=dt","table",0)`  
`=IMPORTHTML("https://fubon-ebrokerdj.fbs.com.tw/Z/ZG/ZG_AA.djhtm","table",0)`  
`=IMPORTHTML("https://tw.tradingview.com/markets/stocks-taiwan/market-movers-losers/","table",0)`    


## Set.has()

### **為什麼 `Set.has()` 是 O(1)？**
`Set` 在 JavaScript 中使用**哈希表（Hash Table）**來儲存元素，因此 `has()` 操作的平均時間複雜度是 **O(1)**。哈希表的特性允許我們能夠在常數時間內檢查某個元素是否存在。

### **為什麼 `Array.includes()` 是 O(n)？**
陣列（Array）是**有序的線性資料結構**，`includes()` 會從頭到尾遍歷陣列來尋找目標值，因此時間複雜度是 **O(n)**。在最壞的情況下，目標元素可能在最後一個位置，導致需要掃描整個陣列。

### **例子**
```javascript
const set = new Set([1, 2, 3, 4, 5]);
console.log(set.has(3)); // O(1) => true

const arr = [1, 2, 3, 4, 5];
console.log(arr.includes(3)); // O(n) => true
```

### **何時該使用 `Set` 而不是 `Array`？**
如果你頻繁需要**檢查某個值是否存在**，而且不需要保留插入順序，那麼 `Set` 是更好的選擇，因為 `has()` 操作比 `Array.includes()` 快得多。

不過，如果你的應用場景需要**保留順序並允許重複值**（例如隊列、列表），那麼 `Array` 仍然是更合適的選擇。

### **優化案例**
如果你有一個**大數據集合**，並且需要多次查詢是否存在某個值，建議使用 `Set`：
```javascript
const largeArray = [...Array(1000000).keys()]; // [0, 1, 2, ..., 999999]
console.time("Array includes");
console.log(largeArray.includes(999999)); // 最後一個元素
console.timeEnd("Array includes");

const largeSet = new Set(largeArray);
console.time("Set has");
console.log(largeSet.has(999999)); // O(1)
console.timeEnd("Set has");
```
在這種情境下，`Set.has()` 會明顯比 `Array.includes()` 快很多。

### **結論**
- **如果頻繁查找，且不需要重複值 ⇒ 用 `Set`**
- **如果需要保留順序或允許重複值 ⇒ 用 `Array`**
- **小型數據集合時，兩者差異不明顯**
- **當數據量很大時，`Set` 的查詢效能優勢會更明顯**

