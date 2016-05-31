
> 1.부모요소가되는건아니니깐 착각하지말기.

> 2.겹쳐도 상관없음. 실제위치는 처음에 자신이있던 위치이지만 상대치를 주면서 
 유체이탈을 할수 있으며 다른 상자와 겹칠수가 있다.

> 3.부모요소에 absolute로 marin 0 을 주면 안먹혀서 relative로 줘야함.

ex)
````
<!doctype html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>relative</title>
    <style type="text/css">
        *{margin: 0; padding: 0;}
        
        .box1{border:1px #f00 solid;
            width:200px;
            height:200px;
            position:relative;
            left:100px;
            top:10px;
        }
        .box2{border:1px #f0f solid;
            width: 200px;
            height: 200px;
            position: relative;
            left:310px;
            bottom:190px;
        }

     
    
          
    </style>
</head>
<body>
    <div class="box1">1</div>
    <div class="box2">2</div>

</body>
</html>
````