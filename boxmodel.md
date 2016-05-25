##  boxmodel  

(잘 이해해야 레이아웃을 잘만들수있음)

***

* width : 너비 (가로)

   ````
    <title>Document</title>
    <style>
       .menu{border:1px #F00 solid;
        width:350px;
        }

 .menu div{
           border:1px #F00 solid;
           width:auto;     ----------------->사이즈에 맞게 자동으로 만들어주는 역할(부모만큼 커지는)
           margin:20px;
           }
    </style>
 </head>
<body>

<div class="menu">
    <div>
        <a href="">test</a><br />
    </div>
</div>
</body>
</html>
 ````

1. min-width :  설정한 값 **이하**로 줄어들지 않음
2. max-width :  설정한 값 **이상**으로 늘어나지 않음

*  height : 높이 (세로) (width auto 와 다름- 나의 컨텐츠만큼)

1. min-height  : 설정한 값 까지는 유지 해주되 그 **이상**으로도 늘어남
2. max-height  : 설정한 값 **까지만** 늘어남

**padding** : 안쪽 여백. 박스의 실제내용을 둘러싸고 있는 영역.(실제내용은 들어갈수 없으며, 여백으로 표현)

**border**  : 테두리 선(선의두께), 상자의 최외각.

**margin** : 바깥 여백. 박스의 바깥쪽에서 다른상자와의 거리. **(위치잡는용도가 아님!)**

**margin겹침** : 상자를 쌓을때  margin끼리는 서로 침범될수 있다는 말인데 a,b 상자 margin중에 더 큰 값만큼만 떨어짐

a가 20 b 20 이라면 상자 사이의 간격은 20 이며,

a가 30 b 20 이라면 상사 사이의 간격은 30이 된다. 

**즉 margin끼리는 서로의 영역을 침범해서 겹치게되는거다.**

* body에는 margin이 기본적으로 8픽셀이있음
    
    ````
    <style>
    html,body{height:100%}
    body{margin:0}     -------------0으로 맞추기
    div{border:1px #F00 solid; height:100%}
    ````

***

##  border 속성

 * border:(전체)

 두께값/색상값/속성값; ------------테두리 스타일 묶어서 지정. ex)  border-right:3px solid blue; / border:1px red solid;

 * border-top:속성값;

 * border-left:속성값;

 * border-right:속성값;

 * border-bottom:속성값;

 * border-width:속성값; -----테두리 두께는 일반적으로 일정하게 하기때문에 width속성을 사용하여 한꺼번에 지정

 * border-style:속성값; ----- dotted(점선),dashed(짧은선),solid(실선),double(이중선)..등등

 > ex) border-style: solid dotted dashed double;

 * border-color:속성값; ------(border-color:red;)
 
 *  border-radius:속성값; -----라운드 해주는 역할(규칙-> 시계방향 10px,20px 넣으면 x표시 모양으로 넣어짐

 > ex) border-radius:50px/20px;  ----------> (css3에만 적용되고 그외 border속성들은 css2에만 적용됨)
````

<head>
    <meta charset="UTF-8">
    <title>Document</title>

    <style>
        div.box{
            width: 100px;height: 100px;
            border-width:1px 2px 3px 4px;
            border-color:red green blue orange;
            border-style: solid dotted dashed double;
            border-radius: 10px 20px 30px
        }
    </style>
</head>
````

***


### margin 속성

 *  margin:0 auto; ----가운데정렬/
위드값이 존재하지 않으면 지켜져야 할게없어서 마진이 먹을게 없다.(위드값 꼭 존재★) 
왼쪽,오른쪽은 오토로 됨.(여백을만들때랑,가운데정렬은 다르다)

 *  margin-top:속성값; ---위쪽여백

 *  margin-right:속성값;

 *  margin-bottom:속성값;

 *  margin-left:속성값;

 * margin:속성값;

 ex)
````
 p {                       -----------------각각 사용하는 경우
      margin-top:30px;
      margin-right:50px;
      margin-bottom:30px
      margin-left:50px;
   }
  p { margin:30px 50px 30px 50px; } -----------한번에 사용하는 경우
 ````

* 위드값 계산 margin

{ width: 200px; height: 200px; border: 1px #F00 solid; padding: 10px; margin:15px; }

전체 가로값 = 가로200+ 선굵기2(1+1)+ 안쪽여백20(10+10)+ 밖의여백30(15+15) =254이다


***

### padding  속성  (margin과 비슷)

 * padding-top:속성값;

 * padding-right:속성값;

 * padding-bottom:속성값;

 * padding-left:속성값;

 * padding:속성값;

 ex)

   ````
   <style>
     {padding:10px 30px 10px 50px; }  --------위,오른쪽,아래쪽,왼쪽순
   </style>
   ````


***

 **background 속성**

 *  background-image:url(파일경로); 

            문서 전체의 배경이미지를 지정하려면 <body>를 앞에 널어준다.

            특정영역에 배경이미지를 만든다면 선택자 자리에(백그라운드 앞에) 태그를 걸어준다.


 *  background-color:색상값;  ----------- background-color:green;

 *  background-position:위치% 위치%; ------ 배경이미지 위치 조절(키워드 키워드center top,center,right bottom..등등가능)
 
 *  background-repeat:속성값; --------배경이미지 반복여부	        

                                      repeat-x  작은이미지가 가로로 반복되는 기능

                                      repeat-y  작은이미지가 세로로 반복되는 기능

 *  background-attachment fixed;  (스크롤을 해도 배경이미지 고정)

 *  background-attachment: local;  ----( 스크롤 하면 컨텐츠와 함께 스크롤)
  
 *  background-size:속성값; 

                           background-size:auto; (원본이미지 그대로 사용)

                           background-size:cover;------>화면의 긴값을 기준으로 그림을 맞춤

		           background-size:contain; --->화면의 짧은값을 기준으로 그림을 맞춤

***
````
<!DOCTYPE html>
<html>
    <head>
        <meta charset="utf-8">
        <title></title>
        <style>
        html,body{height:100%}
        body{margin:0}
        div{border:1px #F00 solid; height:100%;
            background-size:cover;
            background-position: center;
            background-attachment: fixed;
        }
        .unit1{background-image:url(../images/fimg1.jpg)}
        .unit2{background-image:url(../images/fimg2.jpg);
            background-attachment: local; height:300px;
        }
        .unit3{background-image:url(../images/fimg3.jpg)}
        .unit4{background-image:url(../images/fimg4.jpg)}
        </style>
    </head>
    <body>
        <div class="unit1"></div>
        <div class="unit2"></div>
        <div class="unit3"></div>
        <div class="unit4"></div>
    </body>
</html>
````

  