* ul, li의 리스트 태그만 넣는다.
* Table 안에는 테이블 태그만 넣어야 함 (th, tr, td, thead, tbody, tfoot 등은 넣지 않는다.)

###  P
단락. Paragraphs
```
<p>아메리카노는 아메리카노이며, 아메리카노라서 아메리카노이다.</p>
```
###  BR
줄바꿈
```
아메리카노는<br />
아메리카노이며<br />
아메리카노라서<br />
아메리카노이다.<br />
```

### UL
순서가 없는 리스트. UN ORDER LIST
* li (list item) 외에 어떤 태그도 들어갈 수 없다.
* li (list item) 안에는 태그를 넣을 수 있다.
```
<ul>
    <li>아메리카노</li>
    <ol>
      <li><h3>커피</li>
      <li>물</h3></li>
    </ol>
    </li>
    <li>라떼</li>
    <li>애플망고스무디</li>
  </ul>
```

### OL
순서가 있는 리스트. ODER LIST.
```
<ol>
    <li>아메리카노</li>
    <ol>
      <li><h3>커피</li>
      <li>물</h3></li>
    </ol>
    </li>
    <li>라떼</li>
    <li>애플망고스무디</li>
  </ol>
```

### DL
 용어에 대한 리스트. definition list.
* dt (definition term) : 용어에 대한 타이틀.
* dd (definition description) : 용어에 대한 설명.
```
<dl>
      <dt>라떼</dt>
      <dd>커피에 우유를 넣은 차</dd>
      <dd>커피에 우유를 넣은 차</dd>
      <dd>커피에 우유를 넣은 차</dd>

      <dt>라떼</dt>
      <dd>커피에 우유를 넣은 차</dd>
      <ol>
        <li><h3>커피</li>
        <li>물</h3></li>
      </ol>
      </li>
      <dt>라떼</dt>
      <dd>커피에 우유를 넣은 차</dd>
    </dl>
```