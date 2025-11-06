# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with
code in this repository.

## Project Overview

This is a simple Flask Hello World web application with two routes:

- `GET /` - Returns "Hello, World!"
- `GET /hello/<name>` - Returns personalized greeting (e.g., "Hello, Alice!")

The application runs on `http://0.0.0.0:50000` by default.

## Development Commands

### Running the Application

```bash
# Run using uv (recommended)
uv run python app.py

# Or run directly
python app.py
```

The app runs in debug mode by default (`debug=True`), which automatically
reloads on code changes.

### Packaging with PyInstaller

The project uses PyInstaller to create a standalone executable:

```bash
# Single file executable (recommended)
uv run pyinstaller --onefile --hidden-import=copyreg app.py

# Folder-based executable
uv run pyinstaller app.py --hidden-import=copyreg

# Advanced packaging with options
uv run pyinstaller \
    --onefile \
    --hidden-import=copyreg \
    --windowed \
    --icon=icon.ico \
    --name="FlaskApp" \
    --add-data="templates;templates" \
    --add-data="static;static" \
    app.py

# Using the spec file
uv run pyinstaller app.spec
```

**Packaging parameters:**

- `--onefile`: Creates a single executable file
- `--hidden-import=copyreg`: Required for Flask compatibility
- `--windowed`: Hides console window on Windows (for GUI apps)
- `--icon`: Sets application icon
- `--add-data`: Includes additional files (templates/static directories)

### Build Output

- Executable files are created in `dist/` directory
- `dist/app.exe` (single file mode) or `dist/app/app.exe` (folder mode)
- `build/` directory contains temporary build files

## Code Architecture

### Core Application Structure

**app.py** - Main Flask application entry point

- Defines Flask app instance (`app = Flask(__name__)`)
- Two routes defined using Flask decorators:
  - `@app.route('/')` - Root endpoint
  - `@app.route('/hello/<name>')` - Parameterized endpoint
- Development server configuration: `host='0.0.0.0', port=50000, debug=True`

**main.py** - Identical copy of app.py (duplicate entry point)

**app.spec** - PyInstaller configuration file

- Pre-configured Analysis, PYZ, and EXE sections
- Hidden imports: `['copyreg']` (required for Flask)
- Console output enabled (`console=True`)

### Dependencies

**pyproject.toml** - Project configuration

- Python version: >=3.12
- Main dependency: Flask>=3.1.2
- Uses `uv` as the package manager
- Name: "flask-hello-world"

**Package Manager**

- **uv** is used for dependency management (not pip)
- Install dependencies: `uv pip install <package>`
- Run with uv: `uv run python <script>`

### File Responsibilities

- `app.py` / `main.py`: Flask application logic and route handlers
- `app.spec`: PyInstaller build configuration for packaging
- `pyproject.toml`: Python project metadata and dependencies
- `README.md`: Detailed packaging guide and troubleshooting (Chinese)

## Common Development Tasks

### Adding New Routes

Edit `app.py` (or `main.py`) and add new route handlers:

```python
@app.route('/new-endpoint')
def new_endpoint():
    return 'New endpoint response'
```

### Changing the Port

Modify the `app.run()` call in `app.py`:

```python
app.run(debug=True, host='0.0.0.0', port=8080)
```

### Testing the Application

After running the app, verify endpoints:

- http://localhost:5000/ → "Hello, World!"
- http://localhost:5000/hello/Alice → "Hello, Alice!"

## Troubleshooting

**Port already in use:**

```bash
# Windows
netstat -ano | findstr :5000
taskkill /PID <PID号> /F
```

**Packaging issues:**

- Always include `--hidden-import=copyreg` when packaging Flask apps
- Test executable by running from command line to see errors
- Single-file mode has slower startup (解压缩 overhead)

**Missing dependencies in packaged app:**

- Add to `app.spec` hiddenimports or use `--hidden-import` flag

## Key Notes

- The application is extremely simple - only two routes and basic Flask
  configuration
- No database, templates, or static files currently included
- `main.py` is redundant (identical to app.py)
- Debug mode is enabled for development (remove in production)
- Package with `uv run pyinstaller` for proper dependency isolation
