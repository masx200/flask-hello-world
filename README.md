# Flask Hello World - PyInstaller 打包指南

## 项目简介

这是一个简单的Flask Web应用示例，包含两个路由：

- `GET /` - 返回 "Hello, World!"
- `GET /hello/<name>` - 返回个性化的问候语

应用运行在 `http://0.0.0.0:50000`

## 环境准备

### 1. 安装 Python 3.8+

确保你的系统已安装Python 3.8或更高版本：

```bash
python --version
```

### 2. 安装 uv（推荐）

uv 是一个极快的Python包管理器，我们使用它来管理项目依赖：

```bash
pip install uv
```

### 3. 初始化项目

```bash
uv init .
```

这会创建一个 `pyproject.toml` 文件来管理项目配置。

## 安装依赖

### 方法一：使用 uv（推荐）

```bash
# 安装项目依赖
uv pip install pyinstaller flask

# 开发时运行
uv run python app.py
```

## 使用 PyInstaller 打包

### 基础打包（生成文件夹形式）

```bash
uv run pyinstaller app.py --hidden-import=copyreg
```

打包完成后，可执行文件位于 `dist/app/` 目录中。

### 单文件打包（推荐）

```bash
uv run pyinstaller --onefile --hidden-import=copyreg app.py
```

**参数说明：**

- `--onefile`: 将所有文件打包成单个可执行文件
- `--hidden-import=copyreg`: 指定隐藏导入的模块（Flask需要）

### 高级打包选项

```bash
uv run pyinstaller \
    --onefile \
    --hidden-import=copyreg \
    --windowed \
    --icon=icon.ico \
    --name="FlaskApp" \
    --add-data="templates;templates" \
    --add-data="static;static" \
    app.py
```

**所有参数说明：**

| 参数              | 说明                               | 示例                               |
| ----------------- | ---------------------------------- | ---------------------------------- |
| `--onefile`       | 打包为单个可执行文件               | -                                  |
| `--windowed`      | Windows下隐藏控制台窗口（GUI应用） | -                                  |
| `--icon`          | 设置应用图标                       | `--icon=icon.ico`                  |
| `--name`          | 指定可执行文件名称                 | `--name="MyApp"`                   |
| `--add-data`      | 添加额外文件（格式：源;目标）      | `--add-data="templates;templates"` |
| `--hidden-import` | 指定隐藏导入模块                   | `--hidden-import=copyreg`          |
| `--noconsole`     | 隐藏控制台（与--windowed相同）     | -                                  |

### 使用 spec 文件打包

如果你有自定义的 `app.spec` 文件：

```bash
uv run pyinstaller app.spec
```

## 运行打包后的程序

### 方法一：直接运行（单文件模式）

```bash
./dist/app.exe
```

### 方法二：文件夹模式

```bash
./dist/app/app.exe
```

## 验证部署

1. 运行可执行文件
2. 打开浏览器访问：
   - http://localhost:5000/ （应显示 "Hello, World!"）
   - http://localhost:5000/hello/YourName （应显示 "Hello, YourName!"）

## 常见问题与解决方案

### 问题1：打包后程序无法运行

**现象：** 双击exe文件没有反应或报错

**解决方案：**

```bash
# 在命令行中运行，查看错误信息
./dist/app.exe
```

常见原因：

- 缺少依赖库
- 文件路径问题
- 隐藏导入模块缺失

### 问题2：Flask应用无法找到静态文件

**解决方案：** 在打包时添加静态文件路径：

```bash
uv run pyinstaller \
    --onefile \
    --hidden-import=copyreg \
    --add-data="templates;templates" \
    --add-data="static;static" \
    app.py
```

### 问题3：程序启动缓慢

**说明：** 单文件模式首次运行需要解压缩，属正常现象。

**解决方案：**

- 使用 `--onedir`（文件夹模式）代替 `--onefile`
- 或使用 SSD 硬盘提升 IO 性能

### 问题4：端口占用错误

**现象：** `[Errno 10048] Only one usage of each socket address`

**解决方案：**

1. 关闭占用端口的程序：
   ```bash
   netstat -ano | findstr :5000
   taskkill /PID <PID号> /F
   ```
2. 或者修改端口号

### 问题5：缺少 `copyreg` 模块错误

**现象：** ModuleNotFoundError: No module named 'copyreg'

**解决方案：**

```bash
uv run pyinstaller --hidden-import=copyreg app.py
```

## 项目结构

```
Flask Hello World/
├── app.py              # 主应用文件
├── main.py             # 备用启动文件（内容与app.py相同）
├── app.spec            # PyInstaller配置文件
├── pyproject.toml      # uv项目配置
├── dist/               # 打包输出目录
│   └── app.exe        # 最终的可执行文件
├── build/              # 临时构建目录
└── __pycache__/        # Python缓存目录
```

## 性能优化建议

### 1. 减小文件体积

```bash
# 排除不必要的模块
uv run pyinstaller \
    --onefile \
    --hidden-import=copyreg \
    --exclude-module=tkinter \
    --exclude-module=matplotlib \
    app.py
```

### 2. 提升启动速度

- 使用 `--onedir` 模式代替 `--onefile`
- 避免在代码中动态导入大量模块

### 3. 调试模式

```bash
# 开发时保持调试模式开启
uv run pyinstaller --debug=all app.py
```
