#0 INTRODUCTION
#0.1 Welcome
밈 (meme) 생성기
canvas api

#0.2 Requirements
사전 지식
자바스크립트: function, variable, argument, array, event listener 개념 알아야 됨
canvas API 배울 거임

#0.3 Project Setup

#1 THE CANVAS API
#1.0 The Power of Canvas
canvas html element(<canvas></canvas>)는 canvas API의 창
canvas API: 자바스크립트로 그래픽을 그릴 수 있게 해주는 API
WebGL API로 2D or 3D 그래픽 그릴 수 있음

#1.1 Our First Drawing
context = 페인트 브러쉬

자바스크립트한테 얼마나 캔버스가 큰지 알려줘야함.

canvas에서 이미지의 퀄리티를 높이기 위해서 캔버스의 width, height는 자바스크립트 파일에서만 수정함

canvas 좌표: 시작점 x, y =(0,0)

fillRect(x, y, width, height)

html에서 canvas를 작성하고 canvas의 context를 작성.
canvas는 단지 html의 한 element지만 getContext라는 강력한 것을 가지고 있음

#1.2 Paths
fillRect(): 단축 함수. 선을 A에서 B까지 그리고 그걸 fill(단색으로 모양을 다 채움)할지 stroke(선만 보임)할지 선택해야함. 
rect(): 선
마지막 stoke() or fill()할지 골라야 함

fillStyle = "색상": 도형 내부에 사용할 색상

다 같은 경로로 이어져 있음
beginPath(): 새 경로 만듦. 위 경로와 단절

#1.3 move To and line To
moveTo(x, y): 선을 긋지 않으면서 브러쉬 위치 이동
lineTo(x, y): 선을 그으면서 브러쉬 위치 이동

#1.4 Drawing Project One
fillRect: shortcut(지름길) function. fill과 rect 호출.
rect function: moveTo와 lineTo 있음.
strokeRect: 윤곽선만 보여줌
lineWidth: 선의 굵기 설정
context는 순서가 있음. ex) strokeRect() -> lineWidth 하면 strokeRect을 먼저 하고 그 stroke의 style을 나중에 바꿔준게 되므로 변경되지 않음

집만들기

#1.5 Drawing Project Two
arc(x, y, radius, startAngle, endAngle): 원 그리
radius: 반지름. 이 원이 얼마나 클지에 대한 거
startAngle: 원이 시작하는 지점
endAngle: 원을 끝내는 angle

fillStyle을 하기 위해서는 우선 새로운 path가 필요한지 아닌지 생각해야함

사람만들기

#2 PAINTING BOARD
#2.0 Painting Lines
그림판 프로토타입
목표: 보드를 클릭할 때마다 선을 그리는 것

JS는 항상 event라는 걸 줌
우리가 필요한 정보는 클릭했을 때의 위치. (x, y) 형태
-> console.log(event)로 위치 확인
-> 좌표가 (offsetX, offsetY)임을 확인
canvas.addEventListener("click", onClick)

코드에서 moveTo()없다면 처음 그릴 때 두 번 클릭해야됨. 한 번 클릭하면 아무일도 일어나지 않고, 두번째로 클릭하면 선이 이동

canvas.addEventListener("mousemove", onClick): 마우스 움직이면 선 그려짐

const colors =[] : 색을 배열로 가져와서 움직일 때마다, 새로운 선을 그릴 때 마다 색을 달리함

#2.1 Mouse Painting
마우스가 눌려있는 채로 움직일 때부터 손가락을 뗄 때까지 그리기
moveTo() 써야함. 유저의 마우스가 있는 곳에 브러쉬를 움지기고 싶기 때문.

클릭은 마우스를 눌렀다가 뗐을 때 발생
mousedown은 마우스를 누른 채 있는 것만 해당

#2.2 Line width
그림판에 선의 굵기 수정

html에서 <input  id="line-width"  type="range"  min="1"  max="10"  value="5"/> 추가

이 input을 JS에서 먼저 잡아서 더 좋게 만들 수 있음
JS에서 const  lineWidth  = document.getElementById("line-width");

console.log(event.target.value) 하면 콘솔에서 바 움직이면 1~10까지의 값 출력됨. 이 event.target.value를 가지고 ctx.lineWidth에 넣어주기.

#2.3 Paint Color part one
색의 선 바꾸기
color type의 input에 이벤트 리스너를 추가한 후, 함수와 연결하고 ctx를 변경

fillcolor: 도형 안을 채워주는 색상
strokeColor: 선의 색상

#2.4 Paint color part Two
사용자가 색상에 다른 옵션을 주기
미리 만들어진 색상 제공(색상 클릭하면 바로 사용 가능)

colorOptions를 배열로 만든 이유..?
colorOptions는 HTMLCollection임. ArrayLike객체지 배열이 아님

#2.5 Filling Mode
버튼 클릭하면 선을 그리는 대신 색을 채워넣을 수 있도록

한 모드는 캔버스 전체를 채우고, 다른 한 모드는 선을 그리기

#2.6 Eraser
그림판 초기화하는 버튼

사실 destory는 colorpicker에서 하얀색을 선택하고 칠하는 거임. 

#2.7 Recap
복습
range input: 숫자 값으로 수정이 가능하고, 이 값의 최소와 최대를 조절할 수 있음. 또한 단계를 어느정도 증가, 감소할 수 있는지 정할 수 있음
input을 lineWidth input으로 사용
input 값이 바뀔 때마다 이 함수를 실행시키도록 이벤트 리스너를 추가함

#3 MEME MAKER
#3.0 Adding Images

#3.1 Adding Text


