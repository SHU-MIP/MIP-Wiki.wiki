# MIP-Search wiki
## MIP-Search 模块的总体架构
**模块**
* 后端采用 spring boot 框架开发
* 前端采用 vue.js 开发而成，与后端前后端分离，部署于 Nginx 上
* Nginx 层面采用了 openresty 进行了鉴权控制，`Lua` 开发，session 共享采用了 redis 进行保持
* 全部的 MIP 数据采用了 mongoDb 作为唯一的数据存储，交互逻辑均基于 mongoDb,部分系统业务信息和 Log 信息采用 mysql 和 redis 
**架构图**
