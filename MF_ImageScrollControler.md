### MF_ImageScrollControler
## 父级：[MF_ImageScroller](https://github.com/shinku/Monkey.TS/wiki/MF_ImageScroller)
##构造函数

`constructor(_boxnametag:any,width:number,height:number,useFc:Boolean=true) {}`

参照父级参数介绍
`useFc:Boolean 是否开启手势，默认为开启`
#模块功能介绍：

MF_ImageScrollControler直接集成了手势，实现图片上传，缩放，旋转的功能。

# sample：


<div id='uploader'></div>  

<div id="submit"></div>  

<div id="getImg"></div>  

<img id="imgplace" />   

var img=new MF_ImageScrollControler(document.getElementById('uploader'),750,600);  

$("#submit").bind("click",function(){  
    img.load();    
});

$("#getImg").bind("click",function(){
    document.getElementById("imgplace").src=img.pngData;    
})
