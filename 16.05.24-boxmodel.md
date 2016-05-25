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

## [[border 속성]]
## [[margin 속성]]
## [[padding 속성]]
## [[background 속성]]