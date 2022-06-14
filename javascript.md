# javascript介紹

通常簡稱為js，是一種進階的、直譯的**程式語言**。JavaScript是一門基於原型、頭等函式的語言，是一門多範式的語言，它支援**物件導向程式設計**，指令式編程，以及函式

語言程式設計。它提供語法來**操控文字、陣列、日期以及正規表示**式等，**不支援I/O**，比如網路、儲存和圖形等，但這些都可以由它的宿主環境提供支援。它已經由

ECMA（歐洲電腦製造商協會）透
過ECMAScript實作語言的標準化。它被世界上的絕大多數網站所使用，也被世界主流瀏覽器（Chrome、IE、Firefox、Safari、Opera）支援


***
## javascript的連接打法

在html的```<head> </head>```和```<body> </body>```裡打上```<script type="text/javascript" src="檔名.js"> </script>```即可與js檔案連結

如果要在html裡使用js只要將代碼打在```<script> </script>```中即可


***
## javascript的輸出


彈出警告框來顯示數據

``` <script>  window.alert(5 + 6); </script> ```


將內容寫到 HTML 文檔中

``` <script>  document.write()(5 + 6); </script> ```


如需從 JavaScript 訪問某個 HTML 元素

``` <document.getElementById(id)> ```

點擊案件時，後面顯示```document.write();```裡的內容

```
<button onclick="function()">button</button>
<script>
function myFunction() {
    document.write();
}

```


如果您的瀏覽器支持調試，你可以使用 console.log() 方法在瀏覽器中顯示 JavaScript 值。

```
<script> console.log(c); </script>

```


***

## javascript的變數宣告

### 宣告一個可隨意更改其內容的變數

``` 
var 名字=" "
```

宣告一個可隨意更改其內容的區塊區域變數

``` 
let 名字=" "
```

宣告一個只可讀取的不可變常數

``` 
const 名字="
```

**在 JavaScript 中，變數必須使用字母（letter）、下底線（ _）、錢號（$）作為開頭；後面的字員組成可以包含數字（0-9）。JavaScript 是區分大小寫（case secsitive）的，大寫字母（'A' ~ 'Z'）和小寫字母（'a' ~ 'z'）皆可使用且不相等。**

### 變數取值
           
如果輸入以下，就會輸出加起來的值
```
var 早安咖啡

console.log('The value of a is ' + 早安咖啡);
```

## javascript的函式

大致形式如下
```
function 函式的名稱(一個函式參數列表) {
定義函式功能的一些JavaScript語句
}
```

## javascript的迴圈

迴圈提供一個快速又簡潔的方法來重複地做某件事

### for的形式

```
for ([初始表達式]; [條件式]; [遞增表達式]){

要做的事

}
```

### do while的形式

```
do
{
要做的
}
while (條件式);
{

}

```
### while的形式

```

while (條件式);
{
  要做的是
}
```

***


**label提供一個有識別字的陳述式讓你能在程式的別的地方參考。舉個例子，你能使用label 來識別一個迴圈，然後使用break或continue陳述式來指示何時程式該中斷迴圈或是繼續他的執行。**

### label的形式
```
label :
   statement
```

**break陳述式是用來終止一個迴圈，一個switch多重控制選項，或是和一個label陳述式聯合使用。**

### label的形式
```
break;
break label;
```

**continue陳述式可以用於重新開始一個 while , do-while, for, 或 label 陳述式。**
```
continue;
continue label;
```

## 陣列
**對每個獨特屬性的值使用一個準備被執行的有陳述式的自訂迭代掛勾**
```
let arr = [3, 5, 7];
arr.foo = "hello";

for (let i in arr) {
   console.log(i); 
}

for (let i of arr) {
   console.log(i); 
}
```
