# boxmodel  

(잘 이해해야 레이아웃을 잘만들수있음)

***


* width : 너비 (가로) --auto: 나의부모만큼 커져라★ body border:마진을 가지고 있다.
				auto는 마진,등등 규칙을 잡아주되 부모만큼 그 안에서 맞춰주는것.

		min-width  ----- 설정값 이하로 안줄어듬(안보임) 

		max-width----- 설정값 이상으로 안늘어남.     (1000이하까지 줄어들수있다.   
    .box
        {border:1px #F00 solid;
        max-width: 1000px;

		* height : 높이 (세로) --(auto 위드랑다름- 나의 컨텐츠만큼) -->%를 주려면 html,body 부모까지 설정을해줘야함(근거에인해서)

		min-height  -----설정값 최소 200까지는 유지 해주되 그 이상으로 늘어날수있음.min-height:200px;

		max-height -----내가 원하는 수치만큼 까지만 늘어나고 그이상 안늘어남  (컨텐츠만 늘어남)


		*padding :안쪽 여백 - (위드 :100px  패딩 10 : px  보더1px=가로값122px임)

		*border : 바깥 테두리 선 (선의두께) 양옆으로 픽셀을 더해줘여함

		* margin : 바깥 여백


    width:200px;
        height:200px;
        border:1px #F00 solid;
        padding:10px;
        margin: 20px; -------------->가로값262px
★margin은 위치잡는용도가 절대 아님
* 기본적으로 위드값을 집어넣지않아도 오토가 들어감