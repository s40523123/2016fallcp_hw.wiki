Title: W14 練習
Date: 2016-12-16 12:00
Category: Course
Tags: W14
Author: yen

做出名為"40523123"的button，點擊後可輸入訊息，並顯示出來。

    <!-- 導入 Brython 標準程式庫 -->

    <script type="text/javascript" 
        src="https://cdn.rawgit.com/brython-dev/brython/master/www/src/brython_dist.js">
    </script>

    <!-- 啟動 Brython -->

    <script>
    window.onload=function(){
    brython(1);
    }
    </script>

    <script type="text/python3">
    from browser import document
    from browser import alert
     
    def get_input(ev):
        the_input= input("請輸入")
        alert("輸入為:"+str(the_input))
     
    document['ch01'].bind('click',get_input)
    </script>
    <button id="ch01">40523123</button>