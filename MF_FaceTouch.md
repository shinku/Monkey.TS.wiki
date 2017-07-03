# MF_FaceTouch 简介
MF_FaceTouch 是基于Monkey框架的一套手势操作模块。

## 方法介绍
构造函数
construct(name){
}
### 参数介绍：
* name：div的id名
## 使用方式
`var fc=new MF_FaceTouch('divcontent');

//触屏结束之后调用
fc.addEventListener('tapend',handletapend);

function handletapstart(e)

{

console.log(e.data);

}
//单点手势移动过程中调用
fc.addEventListaner('tapmove',handleTapMove);
function handleTapMove(e)
{
console.log(e.data);
}
//两点触控，旋转和缩放时候调用
fc.addEventListener('taprotate',handleTapRotate);
function handleTapRotate(e)
{
console.log(e.data);
}`
e.data为一个MF_Point对象
