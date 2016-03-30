<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title></title>
<style type="text/css">
  *{
      margin: 0;
      padding: 0;
  }
   .box{
       width: 1366px;
       height: 1000px;
       background-color: #4d4d4d;
    }
    .box1{
        width: 180px;
        height: 180px;
        background-color: #535353;

        float: left;
      margin-left:200px;
        margin-top: 200px;
    }
    .photo{
        width: 180px;
        height: 80px;
        transition: all 0.4s linear;
        background-color: #44b549;
    }
    .photo:hover{
        transform:rotate(360deg)  scale(1,1.1);
         -webkit-transform:rotate(360deg)  scale(1,1.1);
    }
    .button{
        /*父元素是绝对定位则子元素的绝对定位按照父元素来定位*/
        position: absolute;
          width: 180px;
        height: 50px;
        line-height: 50px;
        color: #44b549;
        text-decoration: none;
        border: 1px solid rgba(255,255,255,0.8);
       font-family: Georgia, "Times New Roman", Times, Kai, "Kaiti SC", KaiTi, BiauKai, "FontAwesome", serif;
        font-weight: 100;
        display: block;
        margin-top: 50px;
        padding-left: 4px;
        box-sizing: border-box;
        float: left;
    }
  .button .line{
      position: absolute;
      background:none ;
      display: block;
      transition: 0.4s ease;
      -webkit-transition:  0.4s ease;
  }
  .button:hover .line{
      background-color:#fff;
  }
  .button .line-top{
      height: 2px;
      width:0px;
      left: -110%;
      top: -2px;

  }

    .button:hover .line-top{

        width: 180px;
        height: 2px;
        top:-2px;
        left:0;

    }
    .button .line-bom{

        width:0px;
        height: 2px;
        bottom: -2px;
        right: -110%;



    }
    .button:hover .line-bom{

        width: 180px;
        height: 2px;
        bottom: -2px;
        right: -2px;

    }
    .button .line-left{


        width: 2px;
        height:0px;
        left: -2px;
        bottom: -130%;

    }
    .button:hover .line-left{

        width: 2px;
        height:51px;
        left: -2px;
        bottom: -1px;

    }
  .button .line-right{
      width: 2px;
      height:50px;
      right: -2px;
      top: -130%;


  }
  .button:hover .line-right{
      top:0px;
      width: 2px;
      height:50px;
      right: -2px;
  }
</style>
</head>
<body>
<div class="box">

    <div  class="box1">
        <div class="photo"> </div>
        <a href="#" class="button">

            <span class="line line-top "></span>
            <span class="line-bom line"></span>
            <span class="line-left line"></span>
            <span class="line-right line"></span>
            PLAY
        </a>

    </div>

    <div class="box1">
        <div class="photo"> </div>
        <a href="#" class="button">

            <span class="line line-top "></span>
            <span class="line-bom line"></span>
            <span class="line-left line"></span>
            <span class="line-right line"></span>
            PLAY
        </a>

    </div>


    <div class="box1">
        <div class="photo"> </div>
        <a href="#" class="button">

            <span class="line line-top "></span>
            <span class="line-bom line"></span>
            <span class="line-left line"></span>
            <span class="line-right line"></span>
            MI
        </a>

    </div>


</div>
</body>
</html>