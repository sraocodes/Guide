# Managing Multiple Python Environments on macOS (CV & ML Guide)

This guide explains how to create, manage, verify, switch, save, and delete multiple Python virtual environments on macOS, using venv, Homebrew Python, and VS Code. It is designed for workflows involving Computer Vision (CV), Machine Learning (ML), or any project that requires isolated dependencies.

## 1. Prerequisites

Before starting, ensure you have the following:
- macOS (updated)
- Terminal (zsh)
- VS Code installed
- Homebrew installed

Check your current Python version:

```bash
python3 --version
```

## 2. Install a Stable Python Version

For CV/ML stacks, Python 3.10 or 3.11 is highly recommended for stability.

Install via Homebrew:

```bash
brew install python@3.11
```

Verify the installation:

```bash
python3.11 --version
```

## 3. Create a Workspace Directory

It is best practice to keep your projects and environments in a specific location.

```bash
mkdir -p ~/Projects
cd ~/Projects
```

## 4. Create Multiple Virtual Environments

We will create two separate environments: one for Computer Vision and one for Machine Learning.

Run the following commands:

```bash
# Create CV environment
python3.11 -m venv env_cv

# Create ML environment
python3.11 -m venv env_ml
```

Resulting Directory Structure:
```
Projects/
├── env_cv/
└── env_ml/
```

## 5. Activate and Deactivate Environments

To use an environment, you must activate it.

Activate CV Environment:
```bash
source env_cv/bin/activate
```
Your terminal prompt will change to: `(env_cv)`

Activate ML Environment:
```bash
source env_ml/bin/activate
```
Your terminal prompt will change to: `(env_ml)`

Deactivate an Environment:
To exit the current environment and return to the system scope:
```bash
deactivate
```

## 6. Verify Which Environment Is Active

Always verify where your python executable is pointing to ensure you aren't installing packages globally.

Check Python executable path:
```bash
which python
```
Expected Output: `~/Projects/env_cv/bin/python`

Check Python version:
```bash
python --version
```

## 7. Install Domain-Specific Packages

For Computer Vision:
```bash
source env_cv/bin/activate
pip install opencv-python numpy pillow scikit-image gradio
```

For Machine Learning:
```bash
source env_ml/bin/activate
pip install numpy scipy pandas scikit-learn torch torchvision
```

## 8. Identify Environment Purpose

If you forget what an environment is for, check the installed packages.

Command:
```bash
pip list
```

Environment Type | Typical Indicators
--------------- | -------------------
CV Environment | opencv-python, scikit-image, pillow
ML Environment | torch, tensorflow, scikit-learn, pandas

## 9. Saving Dependencies (pip freeze)

`pip freeze` lists the exact versions of all installed packages. This allows you to recreate the environment perfectly on another machine.

1. Save dependencies to a file:
```bash
pip freeze > requirements.txt
```
This saves `requirements.txt` in your current folder.

2. Recreate an environment from the file:
```bash
pip install -r requirements.txt
```

## 10. Using Environments with VS Code

Open VS Code in your project folder.
- Press Cmd + Shift + P
- Type and select: Python: Select Interpreter
- Choose the path relevant to your current work:
  - `env_cv/bin/python` (for CV work)
  - `env_ml/bin/python` (for ML work)

Verify inside the VS Code Terminal:
```bash
python -c "import sys; print(sys.executable)"
```

## 11. Quick Sanity Checks

Run these quick scripts to ensure your libraries are accessible.

CV Sanity Test:
```bash
python - <<EOF
import cv2
print("OpenCV version:", cv2.__version__)
EOF
```

ML Sanity Test:
```bash
python - <<EOF
import torch
print("Torch version:", torch.__version__)
EOF
```

## 12. Cleaning Up: Deleting Environments

You can safely delete an environment when a project is finished or if the environment is broken.

1. Deactivate first:
```bash
deactivate
```

2. Delete the directory:
```bash
rm -rf env_cv
# OR
rm -rf env_ml
```
**Note**: This only deletes the virtual environment folder. Your code and system Python remain untouched.

## 13. Common Mistakes to Avoid

- [ ] Installing packages without activating: This installs them to the global system Python (bad practice).
- [ ] Mixing Dependencies: Keep CV and ML libraries separate to avoid version conflicts.
- [ ] VS Code Interpreter: Forgetting to switch the interpreter in VS Code leads to "Module Not Found" errors.
- [ ] Using sudo: Never use `sudo pip install`.

## 14. Summary

- One environment per domain or project
- Always verify which python is active using `which python`
- Use `pip freeze` to ensure reproducibility
- VS Code interpreter must match the active shell environment
- Delete cleanly (`rm -rf`) when done

This approach keeps your system clean, reproducible, and scalable for long-term development.
