# 基于SpringBoot+Vue的企业设备信息维护系统

**项目编号** `A-066`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-066，基于SpringBoot+Vue的企业设备信息维护系统」。具体材料以回复为准。

## 项目简介

基于Spring Boot + Vue3的企业设备信息维护系统，实现设备全生命周期信息管理，包含设备基础信息管理、设备运维管理、设备报废管理、统计分析、用户权限管理等核心功能。

后端由 DeviceInfoController、DeviceScrapController 承载，对应前端页面 1 个。

#### 适用角色

- **管理员**　拥有系统全部功能权限。
- **普通用户**　拥有设备查询、故障上报、个人中心等基础权限。

#### 核心功能

用户注册（填写基本信息，密码加密存储）。

**首页仪表盘（管理员）**

- **图表2**　月度运维趋势折线图。
- **图表3**　设备分类统计柱状图。
- **图表5**　月度报废趋势折线图。
- **图表6**　部门设备数量柱状图。
- **图表7**　运维成本趋势折线图。

**设备信息管理**

- **搜索条件**　设备编号、设备名称、状态。
- 设备图片上传（组件上传，非URL）。

- **搜索条件**　设备编号、维护类型、状态。

- **搜索条件**　设备编号、审核状态。

**菜单管理**

菜单根据角色权限动态获取。隐藏菜单管理和分配菜单中的菜单管理选项。

**个人中心**

修改个人信息（姓名、手机号、邮箱等）。上传头像（头像同步在右上角显示）。

**数据安全**

用户密码使用BCrypt加密存储，数据库中不保存明文密码。敏感操作（删除用户、审核报废等）需后端二次校验当前用户权限。文件上传限制类型（仅允许jpg/png/jpeg）和大小（不超过5MB），防止恶意文件上传。

**接口安全**

基于JWT（JSON Web Token）进行身份认证，Token设置合理过期时间。后端接口统一进行权限拦截，未登录或无权限的请求返回401/403。前后端输入参数统一校验，防止XSS跨站脚本攻击。

- **界面采用经典后台三栏结构**　顶部栏（系统名称 + 当前用户 + 退出） + 左侧菜单（按模块折叠） + 右侧内容区（路由视图）。菜单项与路由表一一对应，登录后按角色加载。

**界面设计原则**

- **布局**　管理端固定侧边栏 + 自适应内容区。小程序单列纵向滚动，底部 tabBar 不超过 5 项。
- **适配**　管理端最小宽度 1280px。小程序适配 iPhone 与主流安卓机型安全区。

**安全设计**

- **认证机制**　登录成功后签发 Token，后续请求在请求头携带。服务端拦截器统一校验。
- **越权防护**　查询与修改操作均带当前登录用户 ID 作为条件，防止通过改 URL 参数访问他人数据。

**性能优化**

- **分页查询**　列表接口统一使用分页参数（pageNum / pageSize），数据库层 LIMIT，避免全表返回。
- **静态资源**　图片统一存放于 uploads / static 目录，由服务端直接返回，避免重复读写数据库。
- **连接池**　数据库连接由框架连接池统一管理（HikariCP），避免每次请求新建连接。

#### 系统设计

**技术架构**

- **架构模式**　前后端分离，B/S架构。
- **权限模型**　RBAC（基于角色的访问控制）。

sys_role_menu - 角色菜单关联表。

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

## 界面截图

[![演示视频 00:02](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-066/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-066/01.jpg)
[![演示视频 01:33](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-066/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-066/02.jpg)

[![演示视频 01:49](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-066/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-066/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-066/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-066/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-066/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-066/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-066/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-066/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-066/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-066/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-066/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-066/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-066/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-066/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-066/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-066/10.jpg)

图片来自项目原始截图、演示视频截帧。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-066」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
