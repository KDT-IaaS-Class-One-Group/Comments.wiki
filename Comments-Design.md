먼저 chatGPT의 어떤 내용이 들어가야 할 지 요소를 생각해 보아야 한다.

**server.js에서 하는 역할**
1. node express(npm express install) 방식으로 get과 post 방식 사용
2. 소켓 통신(npm [[sockat.io](http://sockat.io/)](http://sockat.io) install)으로 텍스트 전송 방식 사용
3. get으로 index.html 출력
4. post로 index.html의 uploads 버튼을 눌렀을 경우 불러온 이미지와 작성된 텍스트 파일을 upload 폴더에 저장

**index.html(메인)에서 하는 역할**
1. index.html 이미지 파일을 직접 불러 올 수 있고 어떤 파일을 불러왔는지 밑에 파일명 표시, 파일은 upload 폴더에 1번부터 순번이 올라가는 이름으로 표시
2. index.html 텍스트를 입력하고 엔터나 메시지 전송 버튼을 누르면 uploads 폴더에 .txt 파일로 한줄씩 추가되며 한 줄의 끝은 end 1부터 순번이 올라가는 형식으로 표시



**sub.html(서브)에서 하는 역할**
1. index.html 이미지 파일과, 텍스트 파일을 JSON 형식으로 파싱하여 전달하고, upload 폴더에 1번부터 그룹을 결정하여 sub.html로 post방식으로 전달한다.
2. sub.html에서 전달받은 구릅화된 json형식 key값을 출력하여 표시한다.