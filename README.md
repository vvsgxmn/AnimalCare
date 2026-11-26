# 基于SpringBoot+Vue的动物管护系统

![Spring Boot](https://img.shields.io/badge/-Spring%20Boot-6DB33F?style=flat-square&logo=spring-boot&logoColor=white) ![Vue3](https://img.shields.io/badge/-Vue3-grey?style=flat-square) ![MySQL](https://img.shields.io/badge/-MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![MyBatis](https://img.shields.io/badge/-MyBatis-000000?style=flat-square&logo=mybatis&logoColor=white) 

## 项目介绍

本系统是一款面向动物园/救护中心管理员与一线饲养员的动物日常管护平台，针对动物档案分散、饲喂任务靠口头交接、巡检异常难闭环、诊疗记录与栖息地环境脱节、管理层难掌握健康风险等问题，把物种与栖息地档案、动物个体建档、饲喂计划与执行打卡、巡检监测、诊疗病历、饲养员工作台以及管理端数据看板整合到同一套前后端分离工程中，形成“建档—饲喂—巡检—诊疗—复盘”的管护闭环。

系统采用 SpringBoot + Vue 架构，区分管理员与饲养员：饲养员端查看分配动物、执行饲喂与巡检、登记诊疗并上报异常；管理端维护物种栖息地与动物档案、排班式饲喂计划、审核反馈公告并监控健康指标。动物与栖息地配图本地 uploads 映射访问，看板可统计待饲喂、异常巡检与诊疗趋势，适合作为毕设、课设与动物园数字化管护学习参考。

## 主要功能模块

- **统一登录与角色分流**：管理员与饲养员统一入口，JWT 鉴权；按 ADMIN/KEEPER 进入管理后台或饲养员工作台
- **饲养员工作台**：今日待饲喂、待巡检、关注动物与近期诊疗提醒，一站式进入执行页面
- **动物档案**：维护昵称、物种、栖息地、健康状态与形象照，支持按状态筛选与详情查看
- **物种与栖息地**：维护物种百科与栖息地温湿度容量信息，动物入驻时关联绑定
- **饲喂计划与执行**：管理员下达饲喂任务，饲养员按计划打卡执行并记录食量与备注
- **巡检监测**：按栖息地/动物提交巡检结果与异常等级，照片取证，管理端跟踪处理
- **诊疗记录**：登记就诊原因、诊断用药与复诊安排，形成可追溯病历时间线
- **我的动物**：饲养员查看本人负责的动物列表与近期管护动态
- **管理数据看板**：在管动物数、今日饲喂完成率、异常巡检、诊疗量等 KPI 与趋势图
- **公告与反馈**：发布管护规范与值班通知；饲养员提交意见反馈由管理员回复
- **用户与权限**：维护管理员/饲养员账号启停与基础资料
- **本地文件上传映射**：动物照、栖息地照、巡检/诊疗配图统一 uploads，对外 /api/uploads/** 访问

## 技术架构

- **后端**：Spring Boot 2.7 + MyBatis-Plus + JWT + Hutool
- **前端**：Vue 3 + TypeScript + Vue Router + Pinia + Element Plus + Vite + ECharts
- **数据库**：MySQL 8.0

<!-- screenshots-start -->
## 系统截图

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/animalcare/%E7%99%BB%E5%BD%95%E9%A1%B5%E9%9D%A2.png" alt="登录页面" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/animalcare/%E9%A5%B2%E5%85%BB%E5%91%98%E5%B7%A5%E4%BD%9C%E5%8F%B0.png" alt="饲养员工作台" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/animalcare/%E6%88%91%E7%9A%84%E5%8A%A8%E7%89%A9.png" alt="我的动物" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/animalcare/%E5%8A%A8%E7%89%A9%E6%A1%A3%E6%A1%88.png" alt="动物档案" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/animalcare/%E9%A5%B2%E5%96%82%E6%89%A7%E8%A1%8C.png" alt="饲喂执行" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/animalcare/%E5%B7%A1%E6%A3%80%E7%9B%91%E6%B5%8B.png" alt="巡检监测" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/animalcare/%E8%AF%8A%E7%96%97%E8%AE%B0%E5%BD%95.png" alt="诊疗记录" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/animalcare/%E7%AE%A1%E7%90%86%E5%91%98%E6%95%B0%E6%8D%AE%E7%9C%8B%E6%9D%BF.png" alt="管理员数据看板" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/animalcare/%E8%AE%BA%E6%96%87%E5%9B%BE1.png" alt="论文图1" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/animalcare/%E8%AE%BA%E6%96%87%E5%9B%BE2.png" alt="论文图2" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/animalcare/UML%E5%9B%BE%E5%88%97%E8%A1%A8.png" alt="UML图列表" width="600" />

<!-- screenshots-end -->

---

## 接毕业设计和论文

### 作者微信：vvsgxmn  (支持修改、 部署调试、 支持代做毕设)

### 接网站建设、小程序

### 选题+开题报告+任务书+程序定制+安装调试+论文+答辩ppt 都可以做

### 购买地址：[https://www.vvxx.love](https://www.vvxx.love)（vv毕设网）

### 支持 **一键生成 UML 图**：上传项目压缩包即可自动产出功能模块图、用例图、流程图、E-R 图、时序图等全套毕设图表。

### 提供 **免费配套软件下载 + 安装说明 + 部署教程**

![vv毕设网 - 一键画图](https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/uml-draw.png)

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/image-20260825133349317.png" alt="image-20260825133349317" />

⚠️ Bug添加微信**免费修复**，免费修复。其他平台的私信一律不管（微信方便发送文件）
