### text
한줄 입력창

### password
비밀번호 입력시 별(*)로 표시되게 하는 것.

### radio
둘중에 하나만 입력되게 하는 경우. (예, 남.여 선택)

### checkbox
다중입력박스. (예, 취미)

### file
회원가입하고 자기사진을 올리거나, 게시판에 사진을 올릴 때 사용.

### button
링크가 아닌 범용적으로 이동하는 버튼.

### reset
내용을 일괄적으로 초기화 시킴.

### submit
다른곳으로 전송할때 사용. (동작하기 위해서 몇가지 조건이 필요.)

### textarea
여러개로 입력할수 있는 박스(공간).

### select : 선택하는 것. (전화번호 입력시 지역번호 선택 등)

### filedset
* 항목 밖에 선으로 묶어주는 것.
* Legend(박스이름)와 같이 사용한다.

### input 하위목록
1. value - 고정된 이름.
2. placebolder - 표시상 나오는 형식. (입력하면 사라짐)
3. form - action 태그를 넣을 경우, 연결된 주소로 이동함. - action 연동
4. name - 이름을 넣을경우, 주소창에 입력됨 <-> post
5. required : 내용없음. 실패를 표시.
6. post - 태그에 연결되지만 주소창에 안뜸. (보안적) <-> name 연동
7. label - 사용자 인터페이스에 라벨은 부여한다.
8. action - submit을 누루면 aciton에 있는 주소로 이동한다. 폼을 전송할 서버쪽 스크립트 파일을 지정한다. - form 연동
9. method - 폼을 서버에 전송할 http 메소드를 정한다. (get or post) - get, post 연동

### 호환성이 떨어지는 태그 (HTML5 에서만 가능)
1. color
2. date
3. datetime
4. datetime-local
5. email
6. month
7. number
8. rang
9. search
10. tel
11. time
12. url
13. week

### INPUT이 들어가려면 라벨은 꼭 필요하다!

