# css介紹

全名**Cascading Style Sheets**，簡單來說就是**美工**html的部分，故CSS**不能單獨使用**，美工部分包含大小、粗細、顏色、對齊和位置，cSS可以用於設定頁面布局、設定頁面元

素樣式、設定適用於所有網頁的全域樣式


***
## css的連接打法

前面由html裡的**id**和**cals**s作為選擇器(**id屬性不可以數字開頭，數字開頭的ID在 Mozilla/Firefox 瀏覽器中不起作用**)，再由下面的方式使html連結css
```
<head>
<link rel="stylesheet" type="text/css" href="早安咖啡.css">
</head>

```

css編輯主要由兩個結構組成，分別為更改的項目稱為**選擇器**舉例為h，另外一個就是更改地內容舉例為colar，最後以 **;** 當結尾

```h{colar : "blue"};```

**註解**是編輯者在解釋該段代碼時所打出文字的方式，瀏覽器會自動忽略該段文字,CSS註解以 /* 開始,以 */ 結束


***

## 背景

使用```{background-color:顏色;}```這個屬性就能夠改變網頁的背景顏色

如果要使用圖片來做為背景，則使用```{background-image:圖片名;}```等方式來實現

改變背景的舖平方式可以在後面使用```background-repeat:repeat-x;```

位置使用```background-position:位置;```來定位

***

## 字體屬性

如果要改變字體的**顏色**，可以選擇在標籤後面加上```{color:顏色;}```來做改變

改變**字體**的位置可以使用```{text-align:center;}```,```{text-align:right;}```,```{text-align:justify;}```來實現分別為中間,右邊，或使**文字對齊**

改變字體的**大小**可以使用```{font-size:大小}```


```{font-family}``` 屬性設置文本的**字體系列**(**但如果瀏覽器不支持第一種字體，他將嘗試下一種字體**)

## css盒子模型


所有HTML元素可以看當作盒子來看，在CSS裏頭，"**box model**"這一術語是用來設計和佈局時使用。

CSS盒模型本質上是一個盒子，封裝周圍的HTML元素，它包括：**邊距**，**邊框**，**填充**，和**實際內容**。

盒子模型允許我們在其它元素和周圍元素邊框之間的空間放置元素。

### border

使用```{border-style:效果;}```可以在周圍增加邊框的效果

效果有以下幾個

```{border-style:dotted;}:定義一個點線邊框```

```{border-style:dashed;}:定義一個虛線邊框```

```{border-style:solid;}:定義一個實線邊框```

```{border-style:double;}:定義兩個邊框```

```{border-style:groove;}:定義3D**溝槽邊框**(效果取決於邊框的顏色值)```

```{border-style:ridge;}:定義3D**脊邊框**(效果取決於邊框的顏色值)```

```{border-style:inset;}:定義一個3D的**嵌入邊框**(效果取決於邊框的顏色值)```

```{border-style:outset;}:定義一個3D**突出邊框**(效果取決於邊框的顏色值)```

### margin

改變元素的上，下，左，右邊距

```{margin-top:值;}```
```{margin-bottom:值;}```
```{margin-right:值;}```
```{margin-left:值;}```

### padding

padding類似於margin，如果要改變元素的上，下，左，右填充，方法與前者類似

```{padding-top:值;}```
```{padding-bottom:值;}```
```{padding-right:值;}```
```{padding-left:值;}```

## 定位

### static

即沒有定位，遵循正常的文檔流對象，靜態定位的元素**不會受到 top, bottom, left, right影響**

### fixed

``` {position: static;} ```

元素的位置相對於瀏覽器窗口是**固定位置**，所以呢要給它方向的定位

    ``` { position:fixed;
         top:數值;
         right:數值; } ```

### relative

相對定位元素的定位是相對其正常位置(就是原本的位置靠近某邊)

    ``` { position:relative;
         right:數值; } ```

### absolute

絕對精確定位元素的位置

    ``` { position:absolute;
         top:數值;
         right:數值;  } ```

### sticky

 使用 ```{position: sticky;
         top:數值;
         right:數值;
                           } ```可以使其物件定位在網頁的一個位置，隨著網頁的拖拉該物件還是處在相同的位置

* 資料內容參考 [html菜鳥教程](https://www.runoob.com/html/html-tutorial.html)，程式碼為個人編寫









