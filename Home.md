Renderjs 在React的基础上实现H5杂志的基本框架和组件。
# 目录结构
* src 放置所有的源文件，其中renderjs.entry.js是定义库文件的入口，也是webpack打包的root.
* dist 存放由jsx转换出来的js
* lib 生成的renderjs.js库文件

# 系统构建
gulpfile.js定义项目的构建，执行gulp完成整个构建。renderjs的打包由webpack.config.js定义。具体过程 jsx->js, 然后webpack打包。


