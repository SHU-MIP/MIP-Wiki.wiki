## MIP-Search 模块的总体架构
**模块**
* 后端采用 spring boot 框架开发，执行 mvn clean package 即可打包成 war 启动（采用 spring boot 内部 tomcat ）
* 前端采用 vue.js 开发而成，与后端前后端分离，部署于 Nginx 上
* Nginx 层面采用了 openresty 进行了鉴权控制，`Lua` 开发，session 共享采用了 redis 保持
* 全部的 MIP 数据采用了 mongoDb 作为唯一的数据存储，交互逻辑均基于 mongoDb,部分系统业务信息和 Log 信息采用 mysql 和 redis  

**架构图**  
![图](https://raw.githubusercontent.com/SHU-MIP/MIP-Wiki/master/img/flow.png)


## MIP-Block 简单文档
 
* [简单接口和参数，地址->](https://github.com/SHU-MIP/MIP-Wiki/blob/master/BLOCK.md)



## MIP-Search 后端接口
> /m/s
> GET
> 检索接口
> * expression=(String)  表达式
> * page=(Int)  分页页号
> * computed=(Int)  计算参数（0:all,1:comoputed,2:none computed）

> /m/calculate
> GET
> 计算接口，跳转到计算页面，需要查找出计算的id号
> * expression=(String)  表达式
> * computed=(Int)  计算参数（0:all,1:comoputed,2:none computed）

> /m/download
> GET
> 检索结果的excel表格下载，参数同上
> * expression=(String)
> * computed=(Int)


> /m/jsmol
> GET
> jsmol 获取
> * id=(String)  extract表id

> /m/filedownload
> GET
> 详情页面的poscar,static等下载接口
> * mid=(String)  extract表的id
> * filename=(String) poscar或者static的文件名

> /m/userInfo
> GET
> 登录用户信息
> * token=(String)

> /m/info
> GET
> 详情页面的除图片等信息
> * id=(String) extract表id

> /m/imgload
> GET
> 详情页面图片加载
> * jobid=(String)  jobid
> * type=(Int)  分为1与2

> /m/poscarDownload
> GET
> 检索页面 poscar 下载接口
> * expression=(String)  检索表达式
> * computed=(Int)  计算参数
## 前端流程 
* 简单至上，vue.js直接采用引包方式（部分已经改成npm,因为有些问题未部署）
* 所以对于一些数据渲染的接口，全部在index.js 和 info.js 两个文件中，相对来说 index.js 代码量较大。可以依据前端页面的交互来看逻辑。 
 
## 部署指南
**整套服务基于 Linux**
1. 安装 java , redis , mysql , git , mvn等(默认打开redis,否则 MIP-BLock 启动报错)
2. 安装 openresty ，[官网install](https://openresty.org/cn/installation.html)，版本号：nginx version: openresty/1.11.2.2
3. 将  [MIP-Searching](https://github.com/SHU-MIP/MIP-Searching),[MIP-FrontEnd](https://github.com/SHU-MIP/MIP-FrontEnd),[MIP-Block](https://github.com/SHU-MIP/MIP-Block) 代码 下载下来
4. MIP-Searching 的代码安装 mvn 后在项目目录下执行 mvn clean package,生成的 war 包在 target 目录下 ，执行 java -jar xxxxx.war,如果需要长期稳定执行，执行 nohup java -jar xxxxx.war & 命令，输出运行结果在 nohup.out 文件中
5. MIP-FrontEnd 部署于 openresty 目录下，此处需要有 nginx 的实践经验。
6. MIP-Block 建议部署在 openresty 的 html 同级目录下，进入 sbin 目录下，执行 sudo ./nginx -c MIP-Block/conf/nginx.conf 。如果报错，则执行 ./nginx -h 查看 -c 的默认路径。如果报错为 pid 冲突，则代表已经启动，执行 sudo ./nginx -c MIP-Block/conf/nginx.conf -s reload
7. 经过上述 啪啪啪 的操作，浏览器打开 localhost:6699/MIP-FrontEnd/index.html?token=123456789 , 必须带token 为 123456789 , 此处为后台校验参数。
## 部署脚本
地址：https://github.com/zuston/MIP-Script
