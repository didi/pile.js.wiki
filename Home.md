jimu-mobile是滴滴出行企业级前端组开发的一套基于 react 的移动端组件库，jimu-mobile组件库在滴滴企业级产品中极大提高了开发效率，也希望我们的产出能给广大前端开发者带来便捷。

## 特性

质量可靠
由滴滴企业级业务精简提炼而来，经历了一年多的考验，提供质量保障

标准规范
代码规范严格按照eslint Airbnb编码规范，增加代码的可读性

## 架构图
![架构图](http://es-static.xiaojukeji.com/static/web/activity/jimuwiki/jgt2.png)

## 优势

相对于同类型的移动端组件库，jimu-mobile有哪些优势？

组件数量多、体积小
jimu-mobile组件库包含52个组件，体积只有236k（未压缩），并且我们支持单个组件引用，除了常用的基础组件（比如：Button、Alert、Toast、Tip、Content等）外,我们还包含更为丰富的日期、时间、城市、车型组件，包括雷达图、环形加载、刻度尺组件等以及canvas动画图表等

![架构图](http://es-static.xiaojukeji.com/static/web/activity/jimuwiki/sjfx.png)

样式定制
jimu-mobile设计规范上支持一定程度的样式定制，以满足业务和品牌上多样化的视觉需求

多语言
组件内文案提供统一的国际化支持，配置LocaleProvider组件，运用React的context特性，只需在应用外围包裹一次即可全局生效。

## 扫码体验
![jimu](http://es-static.xiaojukeji.com/static/web/activity/jimuwiki/evm.png)

## todo

支持flow/typescript
在代码编译阶段添加静态类型检查的功能。

打包方式 rollup？ webpack？
对比rollup以及webpack打包方式，确定最优方案

引入的 Tree-shaking
深入了解tree shaking特性，并运用到jimu-mobile里

中英文文档
目前只有中文文档，后续我们会添加英文文档，也欢迎感兴趣的同学参与进来

## 总结

开源的是社区，代码仅是很小的一部分
很赞同玉伯的这句话，如果仅仅是把代码开源，而不去努力建设社区，以为社区只是一个从属、无足轻重，那代码开源的意义也不大。没有社区，就没有开源。