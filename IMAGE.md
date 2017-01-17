```
<img src="../images/koala.jpg" alt="나무에 매달려있는 코알라." width="100%">
```

### alt
* 그림에 대한 자세한 설명. (웹접근성. 시각장애인)
* alt는 빈칸으로라도 꼭 남겨둬야 함.

### width
* width값이 있는 경우 화면이 그 값에 맞춰서 비례한다. (**height**도 마찬가지.)
* width와 height값은 거의 사용하지 않는다. -> CSS 사용을 권장.

### usemap
* 사진에서 특정 영역을 표시하는 기능.
* area shape에서 rect 혹은 circle을 선택한 후 영역을 잡고(좌표값으로 영역 설정), map 이름을 정한다.
* img src에서도 usemap에 #맵이름을 설정.
* 이미지 확인할때 tab을 누르면 영역이 잡힌다.

```
<body>
  <img src="../images/koala.jpg" alt="나무에 매달려있는 코알라." 
  width="100%" usemap="#linkarea" />
  <map name="linkarea">
  <area shape="rect" coords="0,300,300,0" href="#" alt="">
  </map>
</body>
...
