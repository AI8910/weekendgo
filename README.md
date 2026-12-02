# Weekend Go · 周末去野

面向大学生的周末城市探索与智能行程规划平台。  
A weekend discovery and itinerary planning prototype for university students.

**在线体验 / Live demo:** [weekendgo.netlify.app](https://weekendgo.netlify.app/)

## 产品背景

大学生周末出行面临活动信息分散、预算有限、天气变化、同伴难找等问题。Weekend Go 将活动发现、行程决策、组队、打卡与攻略分享组织为完整的探索流程。

## 核心功能

- 个性化活动推荐：根据兴趣、预算、天气、距离与同行人数进行规则加权排序。
- 智能行程：生成省钱、休闲、丰富探索三种方案，检查预算及时间冲突。
- 行程调整：根据天气、预算及人数变化提供可比较的备选方案，用户确认后更新。
- 组队与打卡：关联行程、记录照片、评分、实际费用与心得。
- 攻略生成：汇总探索记录，支持复制与图片导出。
- 响应式界面：适配桌面及移动端，内嵌摄影风格场景图片。

## 技术实现

HTML、CSS、原生 JavaScript、LocalStorage。单文件静态网页，无需安装依赖或配置 API 密钥。

当前版本：V2.0.6。天气、活动信息和组队均为演示数据；图片为 AI 生成的场景示意。推荐使用规则算法，未调用生成式 AI 服务；组队未接入多人在线数据库。

## 本地运行

下载 `index.html` 并在浏览器打开。也可以使用任意静态 HTTP 服务器运行。

## GitHub Pages 部署

进入 Settings → Pages → Build and deployment，选择 Deploy from a branch，选择 `main` 与 `/ (root)`，点击 Save。完成后以 Pages 设置页面显示的正式地址为准。

原 Netlify 站点独立保留，仓库更新不会自动改变其已发布内容，除非另外配置持续部署。
