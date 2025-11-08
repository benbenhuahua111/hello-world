# 盈亏日记 · 自托管 Web App

一个开箱即用的记账与盈亏管理小站：**登录、快速记账表单、日/月报表、图表与导出 CSV**。支持多账户、多币种（统一折算为 CNY），自动计算净额（含手续费）。

! 提示：本项目为演示用途，金额使用 `float`，如需严肃财务请替换为 `Decimal` 并做好小数精度与时区处理。

## 功能
- 账号系统（注册 / 登录 / 退出）
- 记录：日期 / 方向（收入/支出）/ 金额 / 手续费 / 币种 / 汇率到 CNY / 账户 / 类别 / 标签 / 备注
- 自动计算净额（CNY）：收入为正，支出与手续费为负
- 仪表盘：今日 / 7 日 / 本月关键指标；最近 30 天日盈亏 + 累计；最近月份盈亏；类别占比（正净额）
- 流水查询：按时间、关键词、方向筛选；分页；删除
- 账户页面：初始余额、盈亏合计、当前余额
- 导出 CSV（支持带筛选条件导出）

## 快速开始（本地）
1. 准备 Python 3.10+
2. 克隆或下载本项目到本地；在项目目录执行：
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # Windows: .venv\Scripts\activate
   pip install -r requirements.txt
   cp .env.example .env  # 可修改 SECRET_KEY / DATABASE_URL
   python app.py
   ```
3. 打开浏览器访问：`http://127.0.0.1:5000`，注册并登录使用。

> 如使用 SQLite（默认），数据文件位于 `data.db`。

## 部署（Render / Railway / Fly.io / Docker）

### Docker 一键启动
```bash
docker build -t profit-tracker .
docker run -p 8000:8000 -e SECRET_KEY=change-me profit-tracker
# 访问 http://127.0.0.1:8000
```

### Render / Railway 指南
- 环境变量：
  - `SECRET_KEY`：任意长随机字符串
  - `DATABASE_URL`：
    - SQLite：`sqlite:///data.db`（适合单实例）
    - PostgreSQL 示例：`postgresql://USER:PASS@HOST:PORT/DBNAME`
- 启动命令：`gunicorn -w 2 -k gthread -t 120 app:app`

> 若平台提供的数据库 URL 以 `postgres://` 开头，本项目会自动兼容为 `postgresql://`。

## 目录结构
```
.
├── app.py              # Flask 应用（含模型、路由、统计）
├── requirements.txt
├── Dockerfile
├── .env.example
├── templates/          # Jinja2 模板（页面）
└── static/             # 样式等静态文件
```

## 常见问题
- **如何导入历史数据？** 目前支持在“流水”页面按筛选导出 CSV。导入可自行扩展一个 `/import` 端点读取 CSV 并批量插入。
- **如何自定义币种与汇率？** 录入时指定币种与汇率（对 CNY），即可统一折算。可扩展自动拉取汇率服务。
- **如何做权限与安全加固？** 建议启用 HTTPS、设置强 SECRET_KEY、使用反向代理、开启 CSRF 保护、使用 `Decimal` 处理金额。

## 许可证
MIT（自用 & 二次开发均可）。

## 示例数据
- 本地演示可运行 `python seed.py` 写入示例数据：
  - 登录邮箱：`demo@example.com`
  - 密码：`demo123`
