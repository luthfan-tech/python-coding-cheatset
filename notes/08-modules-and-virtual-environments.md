# Module Management & Virtual Environments

## Virtual Environments (`venv`)

```bash
# Create a virtual environment
python -m venv venv

# Activate on Windows (PowerShell / CMD)
venv\Scripts\activate

# Activate on macOS / Linux
source venv/bin/activate
```

## `pip` Package Commands

```bash
# Install a package
pip install <package_name>

# Save installed packages
pip freeze > requirements.txt

# Install from requirements.txt
pip install -r requirements.txt
```
