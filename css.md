// * **********  grid布局 ******************* //
/**
 * grid布局
 * 父容器：
 * display: grid;
 * grid-template-rows: 100px 1fr 1fr; // 第一行100px，剩下的平分大小
 * grid-auto-rows: minmax(100, 1fr); // 如果没有指定具体的template-rows则使用auto-rows的大小， minmax是容器的大小范围
 * grid-gap: 5px; // 行距
 * justify-items: center; // 设置最外层容器在其轨道内的对齐方式，start,center,end
 * jusfify-content: space-between; // 设置容器内容的对齐方式
 * align-items;
 * align-content: ;
 * 
 * 子元素：
 * grid-colums: 2 / 4; // 表示起始位置为第二列网格，结束位置为第四列网格
 * grid-rows: 1;
 */

// ******************* 移动端适配方案 ********************** //
// 如何识别设备是移动端的，window.navigator.userAgent。
// 我们的项目使用的是rem + viewPort的适配方案方式
/**
 * 1、方案一： html根元素设置fontSize的大小，1rem = fontSize的大小
 * 2、方案二：vw、vh：屏幕的宽度为100vw，1vw = 1 / 100 屏幕宽度。
 * 3、方案三：百分比布局
 * 4、方案四：px + @media媒体查询
 * 字体一般使用px，可满足屏幕放大，容纳更多内容的诉求
 */

// ******************** 如何实现全网置灰 ********************** //
// HTML根元素设置样式filter: grayscale(1)； 可改变图像的灰度

// ******************** canvas & svg 区别 ******************* //
/**
 * 1、canvas是位图，基于像素的，SVG是矢量图，canvas图像缩放会失真，而svg不会。
 * 2、canvas绘制的图形不会出现在dom结构中，而svg会。
 * 3、canvas基于画布，一旦绘制了，就不能对其中某个图形进行操作。而svg绘制完成，可通过js进行操作修改。
 * 适用场景：
 * canvas适合大数据、需要大量重绘的场景，如游戏。而svg适合高保真的图形图像
 */