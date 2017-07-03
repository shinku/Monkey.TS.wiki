# MF_FaceTouch 简介
MF_FaceTouch 是基于Monkey框架的一套手势操作模块。

## 方法介绍
构造函数
construct(name){
}
### 参数介绍：
* name：div的id名
## 使用方式
`       
        var fc=new MF_FACETOUCH('TEST');
        //单点移动
        fc.addEventListener('tapmove',handleMove);
        function handleMove(e)
        {
            console.log(e.data);
        }
        //滑屏手势终止
        fc.addEventListener('tapend',handleEnd);
        function handleEnd(e){
            console.log('end');
            console.log(e.data);
        };
        //旋转以及缩放
        fc.addEventListener('taproate',handleRotate);
        function handleRotate(e)
        {
            console.log('rotate');
            console.log(e.data);
        }`

e.data为一个[MF_Point](https://github.com/shinku/Monkey.TS/wiki/MF_Point)对象
