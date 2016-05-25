Renderjs 在React的基础上实现H5杂志的基本框架和组件。
# 目录结构
* src 放置所有的源文件，其中renderjs.entry.js是定义库文件的入口，也是webpack打包的root.
* tools 为json->jsx的转换工具
* components 存放针对H5杂志的组件
* dist 存放由jsx转换出来的js
* lib 生成的renderjs.js库文件
* samples 存放项目测试的作品文件
index.html 测试入口，可以通过article=样例文件，制定测试的数据

# 系统构建
gulpfile.js定义项目的构建，执行gulp完成整个构建。renderjs的打包由webpack.config.js定义。具体过程 jsx->js, 然后webpack打包。

# 系统架构
整个系统分为三块：
Me组件，Me交互控制台，Me作品管理和结构。

