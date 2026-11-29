# Smart Class Planning Tool for Academic Advising

CPSC 6177 - Software Design & Development  
Columbus State University | Fall 2026

## Purpose

Our project is a Smart Class Planning Tool that helps students plan which classes to take in upcoming semesters. It uses a student's DegreeWorks audit, the graduate study plan, the four-year course schedule, and information from the CSU CPSC course catalog.

The program checks which courses are completed or in progress, looks at prerequisites and available semesters, and makes a recommended course plan. The plan is saved as an Excel file so students can review it or discuss it with an advisor.

This is a planning tool, not an official graduation check. Students still need to confirm requirements and course availability with their advisor.

## Prerequisites

For the Windows installer:
- A 64-bit Windows computer.
- A DegreeWorks audit downloaded as a PDF with selectable text.
- Permission to install and run the application.

The installed app includes its Python dependencies, so students do not need to install Python to use it.

For running or building from source:
- Python 3.12 or newer.
- Git (if cloning the repository).
- The Python packages listed in `requirements.txt`.
- PyInstaller to build the Windows executable.
- Inno Setup if you want to create the Windows installer.

## Download

Our source code is on GitHub:

https://github.com/blizzard-edge/Academic_Planning_Tool

To get the Windows installer:
1. Open the GitHub repository.
2. Find `SmartClassPlanningTool-Setup.exe` in the main folder.
3. Open the file and download it from GitHub.
4. Save the setup file on your Windows computer.

You can also download the source code using **Code > Download ZIP** on GitHub or clone the repository:

```powershell
git clone https://github.com/blizzard-edge/Academic_Planning_Tool.git
cd Academic_Planning_Tool
```

The repository includes the Python source code, university data files, and the scripts used to build the Windows version.

## Build, Configuration, and Installation

### Install the Windows app

1. Download `SmartClassPlanningTool-Setup.exe`.
2. Double-click it and follow the setup instructions.
3. Open SmartClassPlanningTool from the Start menu or a desktop shortcut if you chose that option.

If you are just using the installed app, you do not need to run any Python commands.

### Run from source

Open PowerShell in the project folder, then run:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

If PowerShell blocks activating the virtual environment, you can use `.\.venv\Scripts\python.exe -m pip install -r requirements.txt` and run the program with the same Python executable instead.

The repository already includes the data files needed by the planner:
- `data/Graduate_Study_Plans.xlsx`
- `data/4_year_schedule.xlsx`
- `data/cpsc_course_catalog.json`

Run `python src/Main.py` to open the file-picker window.

### Build the Windows executable

Install PyInstaller:

```powershell
python -m pip install pyinstaller
```

Then run the build script:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\build_windows.ps1
```

The script packages `src/Main.py` and the required data files. The output is in `dist\SmartClassPlanningTool\`. Keep that whole folder together, including `_internal`. The `.exe` alone is not enough.

### Build the Windows installer

The repository has an Inno Setup script named `iss_script.iss`. It reads files from the `SmartClassPlanningTool\` folder in the repository root, not directly from `dist\`.

If you rebuilt the executable, update the root `SmartClassPlanningTool\` folder with the new executable and supporting files before compiling the installer. Then open `iss_script.iss` in Inno Setup and compile it. The installer output goes into `installer_output\`.

Our Windows build uses PyInstaller for the executable and Inno Setup for the installer. The scripts are included so the same process can be repeated.

## Usage

### Using the installed app

1. Open SmartClassPlanningTool.
2. Click **Browse** and select your DegreeWorks PDF.
3. Choose your degree track.
4. Enter a starting semester, such as `Spring 2027`.
5. Click **Generate Course Plan**.

The app will generate an Excel file and show where it was saved. The default output location for the Windows executable is:

`Documents\SmartClassPlanningTool\recommended_plan.xlsx`

Supported tracks:

| Option | Graduate study plan |
| --- | --- |
| `general` | ACS - General |
| `software` | ACS - Software Dev |
| `ai` | ACS - AI and Data Science |
| `cyber-defense` | CYBR - Cyber Defense |
| `cyber-management` | CYBR - Management |

### Using PowerShell

The command-line option still works. For a DegreeWorks PDF:

```powershell
python src/Main.py --degreeworks-pdf "path\to\degreeworks.pdf" --track general --start "Spring 2027" --output outputs\recommended_plan.xlsx
```

Or use a previously parsed DegreeWorks JSON file:

```powershell
python src/Main.py --degreeworks-json "path\to\student_audit.json" --track software --start "Spring 2027" --output outputs\recommended_plan.xlsx
```

You can use `--max-credits 12` to change the credit limit, or `--no-summer` to skip summer semesters. Run `python src/Main.py --help` to see the available options.

The project also has separate modules for DegreeWorks parsing, study plan and course schedule parsing, CPSC catalog retrieval, prerequisite checks, course offering validation, and Excel export. `Main.py` connects the main planning steps.

## Testing

Run the automated tests from the project folder:

```powershell
python -m unittest discover -s test -q
```

Our last recorded test run passed all 45 automated tests. The tests cover DegreeWorks parsing, invalid inputs, prerequisites, semester planning, course offerings, and Excel output.

We also tested the Windows executable outside the original project folder. With a sample student audit, it scheduled 8 courses with 0 unscheduled and created the Excel file. After adding the file picker, we rebuilt the executable and tested opening a DegreeWorks PDF through the new window.

## Known Limitations

- Some CYBR courses are missing from the CPSC catalog data, so estimated credits need advisor verification.
- General elective and MSOL placeholders are not assigned specific courses automatically.
- The planner follows scheduling requirements but does not guarantee the fastest graduation plan.
- Some prerequisite and concurrent-enrollment cases need advisor confirmation.
- More DegreeWorks PDF layouts still need testing.
- The planner currently uses Fall 2026 as its reference semester for in-progress courses.

## Privacy

Student DegreeWorks records may contain private information. Do not upload personal audits or student details to GitHub.

The local parsed DegreeWorks JSON and `outputs\` folder are excluded through `.gitignore`.
