### Width
width:auto 부모만큼의 의미. (박스의 부모는, 바디)
* {width:100%; margin:100px} = 100%+100px
* {width:auto; margin:100px} = 부모만큼 늘어나니 화면에 딱 맞게 늘어남.

예제.
```
<html>
  <head>
  <meta charset="utf-8">
  <title>Box Model</title>
  <style>
.menu{width: 500px;height: 200px; border:1px #f00 solid;}
 .inner{border:1px #f00 solid; width:auto; margin: 10px; }
  </style>
  </head>
  <body>
  <div id="box" class="bd blue"></div>
  <p class="bd"></p>
  <div class="menu">
  <div class="inner">메뉴리스트 </div>
  </div>
  </body>
```
* 만약 계산을 해야할 경우.
20씩 뗀 값에 보더값+2만큼 width값이 바뀔때마다 다시 계산한다.
```
.menu{width: 500px;height: 200px; border:1px #f00 solid;}
.inner{border:1px #f00 solid; width:482; margin: 10px; }
```

### height
상대값을 주려면, 부모값이 있어야 그 기준으로 100%가 생긴다.
* 즉, html값을 지정해 준다.
* width:auto -> 부모만큼
* height:auto -> 컨텐츠 만큼
```
<style>
    html{height:100%}
    body{height:10%}
   .box{height:100%;; border:1px #f00 solid;}
</style>
```

### margin, padding
박스이미지![박스이미지](https://cdn.filepicker.io/api/file/4XNqriWaTAqdsIo7hIWq)
박스이미지2![박스이미지2](https://www.evernote.com/shard/s668/res/340d0370-d40d-4127-b96c-dbb2aa68ae53)

