# html介紹
全名為**HyperText Markup Languagehtml**的超文本標記語言 ,網頁瀏覽器可以讀取HTML檔案，將其彩現成視覺化網頁，HTML描述了一個網站的結構語意隨著線索的呈現，

成為一種標記語言而**非程式語言**。 身為與css和javascript的**架構**一職HTML 包含了一系列的**元素**（[elements]），而元素包含了**標籤**（[tags (en-US)]）與**內容**

（content），我們用標籤來控制內容的呈現樣貌，例如這樣```<html>  </html> ```，改變字體大小、斜體粗體、在文字或圖片設置超連結等。

***

## html的雛型 ##
大致上一開始編寫html時的樣子大概為大致上一開始編寫html時的樣子大概為

```<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    




    
</body>
</html> 
```

***

```<html>文字<html>```
首先< >為**起始標籤**,</ >則為**結束標籤**,標籤裏頭的文字稱為**內容**，最後三者統合起來就稱為一個元素

***

```<!DOCTYPE html>```
為文件類型
***
```<html></html>```
稱為根元素（root element），包含了所有顯示在這個頁面上的內容。
***
```<head></head>```
裡面放的是你想涵括的重要資訊，但不會顯示於網頁瀏覽者眼前的。

舉例來說，```<head></head>```裏頭的Meta 標籤可以用來提供網頁的內容資訊給瀏覽器或存取網頁的服務使用，例如常見的網頁內容描述（Description）、適用的螢幕解析度（Viewport）

    ```
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    ```

***
再來就是最重要的```<body></body>```了，裡頭所打的內容，會呈現在網頁上，例如我所製作的個人網站如下

```<body>
    <h1>家成の個人網站</h1>

    <hr>
    <pre>
        
        <h2>個人資訊</h2>
        
學歷:陳平國小 → 大德國中 → 忠明高中 → 金門大學

科系:資訊工程學系
    
生日:2003/5/13


<a href="https://www.instagram.com/alice69ouo/"><img src="https://pic.pimg.tw/sugarbunny0516/1475641965-2227856298.png"width="10%"></a>



<hr>       
        <h2>個人興趣</h2>
喜歡運動也喜歡看漫畫

專長運動為拳擊

<img src="https://scontent.fkhh2-2.fna.fbcdn.net/v/t1.15752-9/284015161_2234067580101603_4779253696408692654_n.jpg?stp=dst-jpg_p206x206&_nc_cat=101&ccb=1-7&_nc_sid=aee45a&_nc_ohc=lRsz5Go8rpQAX-ka9dY&_nc_ad=z-m&_nc_cid=0&_nc_ht=scontent.fkhh2-2.fna&oh=03_AVKTa1JGVT2MbXugXfhT5hwRE2gaUEQXjQNq7eLRlrhkRQ&oe=62B99DE4">

在2016年拿下

‧台中市市長盃拳擊錦標賽<style font ="red"冠軍></style>
        
‧全國總統盃拳擊錦標賽亞軍 
        
‧世界青少年錦標賽國手選拔優勝

 


<img src="https://scontent.fkhh2-2.fna.fbcdn.net/v/t1.15752-9/284164250_285633280367731_4164195457590192833_n.jpg?stp=dst-jpg_p206x206&_nc_cat=111&ccb=1-7&_nc_sid=aee45a&_nc_ohc=TgbczOVdQosAX_1sYQJ&_nc_ad=z-m&_nc_cid=0&_nc_ht=scontent.fkhh2-2.fna&oh=03_AVLfyI-b-6Wx5dHuHdXr8ObdFOwLbVr3UeL-__Oo6nhImA&oe=62BB853A">
        



    </pre>
</body>
```

***
## 標題 ##
```<h>早安咖啡</h>```為標題，大小依序由1到6**變小**

***
## 段落 ##
```<p>早安咖啡</p>```為一種最常見的方法

早安咖啡

```<li>早安咖啡</li>```為**清單式**的段落

．早安咖啡

．早安牛奶

```<br>早安咖啡</br>```使文能跳到下一行

早安咖啡

早安牛奶

```<pre>早安咖啡</pre>```為一種使文字**原始**排列的方法，可以不用使用```<br></br>```也能跳行的方法

早安咖啡

早安牛奶

```<hr>早安咖啡</hr>```產生一條分隔線

早安咖啡

***

早安牛奶

***

## 連結 ##
連結對於網頁來說是非常重要的，要加上連結就要使用```<a></a>```，a代表著anchor

而在```<a></a>```的元素裏頭也要包含著```<href = " ">```的屬性

```<a href="https://github.com/dallas145/wp110b/wiki/HTML">這個頁面的連結</a>```

[連結](https://github.com/ccccourse/wp110b/issues)

* 資料內容參考 [html菜鳥教程](https://www.runoob.com/html/html-tutorial.html)，程式碼為個人編寫




