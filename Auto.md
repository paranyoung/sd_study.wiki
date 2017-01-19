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
* margin : border의 바깥영역
* padding : border의 안쪽영역

![박스이미지](https://cdn.filepicker.io/api/file/4XNqriWaTAqdsIo7hIWq)

![박스이미지2](https://www.evernote.com/shard/s668/res/340d0370-d40d-4127-b96c-dbb2aa68ae53)

* 속성값이 2개일경우, 마주보는 값과 동일하게 작성된다.
* top=bottom, left=right
* 모든값은 시계방향으로 작성된다.
* margin값이 4개일때

![마진값4개](https://www.evernote.com/shard/s668/res/8d5e6709-81a3-47ca-87a4-c9d4ab954c91)

* margin값이 2개일때

![마진값2개](https://www.evernote.com/shard/s668/res/1e10e015-f3ae-47af-a0da-06eaf4bfff7a)

* width:100px margin: 0, auto - 네모값이 그대로 여백이 변함
```
box{border:1px #f00 solid; width:auto; height:100px; margin:0 100px;}
```
* width:auto magin: 0 100px - 여백은 그대로 네모값이 변함
```
.box{border:1px #f00 solid; width:100px; height:100px; margin:0 auto;}
```

### border
선
* border-radius : 곡선을 만듬. 호환성이 낮다. cs3에서 가능.
* border-radius:50%는 원형이 된다.
* 버튼만들기
![버튼만들기](https://www.evernote.com/shard/s668/res/fd8c6dd1-81e8-4fbe-ab96-aa371eaffc9c)
