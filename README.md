# AeroNetB Traceability Dashboard - 使用说明

本项目是一个基于 FastAPI + SQLite 的可追溯性仪表盘，包含以下数据表与功能：
- 供应商（Suppliers）
- 零件（Parts）
- 供应商-零件关联（Supplier-Part）
- 零件批次（Part Batches）
- 飞机组件（Aircraft Components）
- 保留 5.2 原材料追溯、批次追溯关系、质量风险预警的 API

## 运行环境
- Windows（已测试）
- Python 3.8+

建议使用虚拟环境（项目根目录已有 `.venv` 可复用）。

## 快速开始（源码运行）
1. 安装依赖：
   ```powershell
   pip install -r requirements.txt
   ```
2. 启动服务：
   ```powershell
   python -m uvicorn main:app --host 127.0.0.1 --port 8000
   ```
3. 打开浏览器访问：
   - 仪表盘页面：http://127.0.0.1:8000/dashboard
   - 初始管理员账号：用户名 `admin`，密码 `admin123`

## 界面功能
- 顶部登录后可进行数据创建与删除（管理员权限）。
- 选项卡切换五张新表：供应商、零件、供应商-零件关联、零件批次、飞机组件。
- 支持搜索、分页、删除操作；创建表单需管理员登录。

## API 速览（部分）
- 供应商：
  - GET `/suppliers`，POST `/suppliers`，GET/DELETE `/suppliers/{id}`
- 零件：
  - GET `/parts`，POST `/parts`，GET/DELETE `/parts/{id}`
- 供应商-零件关联：
  - GET `/supplier-parts`，POST `/supplier-parts`，GET/DELETE `/supplier-parts/{id}`
- 零件批次：
  - GET `/part-batches`，POST `/part-batches`，GET/DELETE `/part-batches/{id}`
- 飞机组件：
  - GET `/aircraft-components`，POST `/aircraft-components`，GET/DELETE `/aircraft-components/{id}`

## 打包为单文件 EXE
本项目提供了 `build_exe.py` 脚本使用 PyInstaller 进行打包，并自动包含静态与模板资源。

1. 安装打包工具：
   ```powershell
   pip install pyinstaller
   ```
2. 执行打包脚本：
   ```powershell
   python build_exe.py
   ```
3. 生成结果：
   - `dist/main.exe` 为可执行文件。
   - 脚本同时将 `static/` 与 `templates/` 复制到 `dist/`，确保运行时能找到前端资源。

### 运行 EXE
在 `dist/` 目录下双击 `main.exe` 或在终端运行：
```powershell
./dist/main.exe
```
默认监听地址为 `127.0.0.1:8000`，浏览器访问 `http://127.0.0.1:8000/dashboard`。

## 常见问题
- 端口被占用（10048）：已有服务在 8000 端口运行。可结束旧进程或改用其他端口启动：
  ```powershell
  python -m uvicorn main:app --host 127.0.0.1 --port 8001
  ```
- 登录失败：确保使用初始管理员账号 `admin / admin123`，或通过数据库手动创建用户。
- 时区与日期：前端批次日期使用 `datetime-local`，后端存储为 ISO 字符串。

## 开发与测试建议
- 数据约束：后端已做唯一性与外键校验，如：`part_batches.batch_no` 唯一，`supplier_parts.supplier_id/part_id` 必须存在。
- UI 增强：建议后续将 ID 输入改为下拉选择（需在表单加载时拉取 `suppliers` 和 `parts` 列表）。
- 自动化测试：可使用 `pytest` 添加基本 CRUD 测试，覆盖成功与失败场景。

