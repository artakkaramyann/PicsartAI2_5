# Setup Guide: Git, Python and VS Code on a Mac

This guide sets up everything you need for the practice sessions. Do it **at home, before the first lesson**, step by step. Do not skip steps.

**Time:** about 60-90 minutes. Most of it is waiting for downloads, so plan a free evening.
**You need:** a Mac, internet, and your Mac login password.
**At the end:** your own notebook in VS Code draws a chart with the title **It works!**

## What you will install

| Program | What it is for |
|---|---|
| **Git** | Downloads the course materials and gets updates |
| **Python** | Runs your code |
| **VS Code** | The editor where you write and run notebooks |
| **Python and Jupyter extensions** | Let VS Code work with Python and notebooks |
| **pandas, matplotlib, seaborn** | The Python libraries we use in class |

## The plan

| Part | Steps | Result |
|---|---|---|
| A. Install programs | 1-5 | Git, Python and VS Code work |
| B. Get the course materials | 6-7 | The course folder is open in VS Code |
| C. Python environment | 8-9 | The libraries are installed |
| D. First notebook | 10-12 | A test chart appears |
| E. Every lesson | 13 | You have the newest materials |

## How to read this guide

- Text in a grey box is either a **Terminal command** or **notebook code**. The guide always says which one.
- **To run a Terminal command:** copy it (**Cmd + C**), click inside the Terminal window, paste it (**Cmd + V**) and press **Return**.
- Copy commands exactly. One wrong letter or a missing space is enough to break a command.
- Run **one command at a time**: paste one line, press Return, wait until the Terminal shows the prompt again (the line ending with `%`), then paste the next one.
- After each step there is a **Check**. Do not go to the next step until the check works.
- **Cmd** is the Command key (⌘) next to the space bar.

---

# Part A. Install programs

## Step 1. Open the Terminal

The Terminal is a window where you type commands for your Mac.

1. Press **Cmd + Space**. The Spotlight search bar appears.
2. Type `Terminal` and press **Return**.
3. A window with text opens. The last line ends with `%`. This line is the **prompt**: the Terminal waits for your command.

**Check:** run this Terminal command:

```
echo hello
```

The Terminal answers `hello`. Keep the Terminal open for the next steps.

## Step 2. Install Git

On a Mac, Git comes with Apple's **Command Line Tools**. First, check if you already have it. Terminal command:

```
git --version
```

**Case A.** You see `git version 2.xx.x (Apple Git-...)`. Git is already installed. Go to Step 3.

**Case B.** A window appears and says that the `git` command requires the *command line developer tools*. Then:

1. Click **Install** (not "Get Xcode").
2. Click **Agree** for the license.
3. Wait until the download finishes (5-20 minutes), then click **Done**.
4. Run `git --version` again.

**Check:** you see `git version 2.xx.x`. The numbers can be different, that is fine.

## Step 3. Install Python

Your Mac may already have an old Python. We install a new one from the official website.

1. Open **https://www.python.org/downloads/** in your browser.
2. Click the big yellow button **Download Python 3.x.x** (the newest version). A file ending in `.pkg` downloads.
3. Open the downloaded file (in the **Downloads** folder or in the browser's download list).
4. In the installer, click **Continue**, **Continue**, **Continue**, **Agree**, **Install**.
5. Enter your Mac password when asked, then wait.
6. When you see "The installation was completed successfully", click **Close**. If it asks about the installer file, click **Move to Trash**.
7. A Finder window with a folder **Python 3.x** may open. You can close it.
8. **Quit the Terminal completely**: click the Terminal window and press **Cmd + Q**. Then open it again like in Step 1. Only a new Terminal sees the new Python.

**Check:** in the new Terminal, run:

```
python3 --version
```

You should see `Python 3.14.x` or newer (for example `Python 3.15.2`).

**If you see `Python 3.9.6`:** that is the old Python of your Mac. Quit the Terminal with **Cmd + Q**, open it again and repeat the check. If it still says 3.9.6, run `which python3` and send the answer to your TA.

## Step 4. Install VS Code

1. Open **https://code.visualstudio.com/** in your browser.
2. Click **Download for macOS**. A `.zip` file downloads. (If you are on the download page, choose **Mac**, the "Universal" version.)
3. Open the **Downloads** folder in Finder. Safari unpacks the zip by itself, so you see an app called **Visual Studio Code**. If you only see the `.zip` file, double-click it.
4. **Drag Visual Studio Code into the Applications folder** (in the Finder sidebar on the left). This is important: if VS Code stays in Downloads, its updates will not work.
5. Open **Applications** and double-click **Visual Studio Code**.
6. macOS asks: *"Visual Studio Code" is an app downloaded from the Internet. Are you sure you want to open it?* Click **Open**.
7. **Optional:** to keep VS Code in the Dock, right-click its icon in the Dock and choose **Options → Keep in Dock**.

**First start.** VS Code asks you to sign in for GitHub Copilot (an AI helper). You do not need an account for this course. Click **Continue without Signing In** in the bottom-right corner:

![First start: continue without signing in](screenshots/01_signin.png)

Next, VS Code asks for a color theme. Choose any theme you like, then click **Get Started**. (The screenshots in this guide use **Light 2026**. The picture above is dark because it comes before this choice.)

![Choose a theme](screenshots/02_theme.png)

Now you see the **Welcome** page. The **Chat** panel on the right is for AI chat. We do not need it, so you can hide it with the button in the top-right corner:

![The Welcome page](screenshots/03_welcome.png)

**Check:** VS Code is open, and it is in your **Applications** folder.

## Step 5. Install the Python and Jupyter extensions

Extensions add new features to VS Code. We need two of them, both made by **Microsoft**.

1. In the left bar of VS Code, click the **Extensions** icon (four small squares), or press **Cmd + Shift + X**.
2. In the search field at the top, type `Python`.
3. Click the extension **Python** by **Microsoft**. Its page opens. Click the blue **Install** button.
4. Search for `Jupyter`. Click **Jupyter** by **Microsoft**, then **Install**.

On the extension page, check the publisher: it must be **Microsoft** with a blue check mark. This screenshot was taken after installing, so it shows **Uninstall** where you see the blue **Install** button. Do not click **Switch to Pre-Release Version**.

![The Python extension page](screenshots/05_extension_python.png)

Some helper extensions install automatically with them (for example **Pylance**, **Python Debugger**, **Jupyter Keymap**). That is normal. **Do not install anything else**, for example the extensions under **Recommended**. VS Code may also open a page "Get Started with Python Development". You can close it.

**Check:** clear the search field. Under **Installed** you see **Jupyter** and **Python**:

![Installed extensions](screenshots/04_extensions_installed.png)

---

# Part B. Get the course materials

## Step 6. Download (clone) the course repository

All course materials live in a **repository** on GitHub. A repository is a project folder that Git keeps track of. "**Clone**" means: download a copy of it to your computer. Later, one command downloads the new materials into the same folder (Step 13).

You do **not** need a GitHub account or a password: the repository is public.

We keep the course in a folder **Projects** in your home folder.

**Why not Desktop or Documents?** On many Macs these folders are copied to iCloud. iCloud can remove files from your Mac to save space, and then Python cannot find them. The `Projects` folder is safe.

Run these Terminal commands, **one at a time**.

**1.** Create the folder `Projects`:

```
mkdir -p ~/Projects
```

**2.** Go into it:

```
cd ~/Projects
```

**3.** Clone the course:

```
git clone https://github.com/artakkaramyann/PicsartAI2_5.git
```

You see lines like `Cloning into 'PicsartAI2_5'...` and `Receiving objects: 100%`.

**4.** Look inside the new folder:

```
ls PicsartAI2_5
```

**Check:** you see `Practice_01` and `Practice_02` (and later more folders).

## Step 7. Open the course folder in VS Code

1. In VS Code, click **File → Open Folder...** in the top menu.
2. In the window that opens, press **Cmd + Shift + H**. This jumps to your home folder (the one with a house icon and your name).
3. Double-click **Projects**, click **PicsartAI2_5** once, then click **Open**.

Now VS Code must **trust** the folder, otherwise Python and notebooks do not work. You see one of two things:

**Case A.** A window asks *Do you trust the authors of the files in this folder?* Click **Yes, I trust the authors**.

**Case B.** A grey bar at the top says *Restricted Mode is intended for safe code browsing*. Click **Manage** in this bar:

![The Restricted Mode bar](screenshots/06_restricted_banner.png)

A page **Workspace Trust** opens. Click **Trust**, then close the page with the **×** in its top-right corner:

![Click Trust](screenshots/07_trust.png)

On the left you now see the **Explorer** with the course folders. Click a folder to open or close it:

![The course folder in VS Code](screenshots/08_explorer.png)

**Check:** the top of the Explorer says **PicsartAI2_5**, and inside you find `Practice_02` → `student`.

**Important:** always open the **whole PicsartAI2_5 folder**, not one file and not a subfolder. Next time you can use **File → Open Recent**.

---

# Part C. Python environment

## Step 8. Create a virtual environment

A **virtual environment** is a separate Python just for this course, like a separate toolbox. It lives in a folder called `.venv`. All libraries go there, so they do not mix with other projects.

From now on we use the Terminal **inside VS Code**. Open it with the menu **Terminal → New Terminal**. It opens at the bottom of the VS Code window.

**1.** Check that you are in the course folder. Terminal command:

```
pwd
```

The answer must end with `/Projects/PicsartAI2_5`.

**2.** Create the environment:

```
python3 -m venv .venv
```

It takes a few seconds and prints nothing: **no message means it worked**. A new folder `.venv` appears in the Explorer. VS Code may also ask *We noticed a new environment has been created. Do you want to select it for the workspace folder?* Click **Yes**. If there is no question, that is fine too.

**3.** Turn the environment on (**activate** it):

```
source .venv/bin/activate
```

**4.** Check which Python the environment uses:

```
python --version
```

**Check:** the prompt now starts with `(.venv)`, and the Python version is 3.14 or newer. For example:

```
(.venv) student@MacBook PicsartAI2_5 % python --version
Python 3.15.2
```

If you see `Python 3.9.6`, you made the environment with the old Python. Go back to Step 3, then delete the `.venv` folder (right-click it in the Explorer → **Delete**) and repeat Step 8.

## Step 9. Install the libraries

The file `Practice_02/student/requirements.txt` lists the libraries we need. Check that you see `(.venv)` in the prompt, then run this Terminal command:

```
python -m pip install -r Practice_02/student/requirements.txt
```

You see many lines with `Collecting ...` and `Downloading ...`. It takes 1-3 minutes. At the end there is a line that starts with `Successfully installed ...`.

A line `[notice] A new release of pip is available` is fine. You can ignore it.

**Check:** run this Terminal command:

```
python -c "import pandas, seaborn; print('All good!')"
```

The answer is `All good!`.

**Next time:** when you open a new Terminal in VS Code, look at the prompt. If it does not start with `(.venv)`, run `source .venv/bin/activate`.

---

# Part D. First notebook

## Step 10. Create a notebook

A **notebook** (`.ipynb` file) has **cells**. You write code in a cell, run it, and the result (a table or a chart) appears right under it.

**Rule:** put each notebook in its **project folder**, next to the `data` folder. Then pandas finds the data files with a short path like `data/marathon_results.csv`.

1. In the Explorer, open `Practice_02` → `student`.
2. **Right-click** the folder `project_1_marathon` and choose **New File...**. (On a trackpad: click with two fingers, or hold **Control** and click.)
3. Type the name `setup_test.ipynb` and press **Return**. The name must end with `.ipynb`.

The notebook opens with one empty cell.

## Step 11. Select the kernel

The **kernel** is the Python that runs your notebook. It must be the Python from `.venv`.

**1.** Click **Select Kernel** in the top-right corner of the notebook. (In this screenshot the code from Step 12 is already in the cell. Your cell is still empty, that is fine.)

![The Select Kernel button](screenshots/09_select_kernel_button.png)

**2.** A list opens at the top of the window. Click **Python Environments...**.

![Choose Python Environments](screenshots/10_kernel_python_envs.png)

**3.** Click the line with **.venv**. It shows `.venv/bin/python`, has a star and the word **Recommended**.

![Choose the .venv kernel](screenshots/11_kernel_venv.png)

**Do not choose** the other lines: not the one with **Global Env**, and not `/usr/bin/python3` (Python 3.9, the old Python of your Mac). They do not have the course libraries.

**Check:** the top-right corner of the notebook now shows **.venv (Python 3.x.x)**.

## Step 12. Run a test cell

Click into the empty cell and paste this **notebook code**:

```python
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

df = pd.read_csv("data/marathon_results.csv")
print("pandas", pd.__version__)
print("rows, columns:", df.shape)

sns.barplot(x=["Mon", "Tue", "Wed"], y=[3, 5, 2])
plt.title("It works!")
plt.show()
```

Press **Shift + Return** to run the cell (or click the small triangle to the left of the cell). The first run can take 10-20 seconds.

**Check:** under the cell you see `pandas 3.x.x`, then `rows, columns: (800, 7)`, and a small bar chart with the title **It works!** Press **Cmd + S** to save the notebook.

![The test cell works](screenshots/12_test_cell.png)

**Congratulations, your computer is ready for the course!**

Useful keys in a notebook:

| Keys | What they do |
|---|---|
| **Shift + Return** | Run the cell and go to the next one |
| **Cmd + S** | Save the notebook |
| **Esc** | Leave the cell (needed for the keys below) |
| **B** | Add a new cell below |
| **M** | Change the cell to text (Markdown) |
| **Y** | Change the cell to code |

---

# Part E. Every lesson

## Step 13. Get the newest materials (git pull)

New tasks and data appear in the repository before each lesson. To download them:

1. Open the course folder in VS Code (**File → Open Recent → PicsartAI2_5**).
2. Open a Terminal: **Terminal → New Terminal**.
3. Run the Terminal command below.

```
git pull
```

You see `Already up to date.` (nothing new) or a list of changed files.

**Check:** the new materials (for example a new `project_...` folder) appear in the Explorer.

## Rules for your own work

These rules keep `git pull` working:

- **Do not change, rename or delete the course files** (task files, CSV files in `data/`). Read them, but do not edit them.
- **Write your code only in your own new files**, for example `Practice_02/student/project_1_marathon/my_project_1.ipynb`. Git never touches files that you created yourself.
- If you want to change a CSV file, save the result as a **new** file with a new name.

---

# Troubleshooting

Find the message you see, then do what is written under it.

### `xcrun: error: invalid active developer path`

Command Line Tools are missing. Run `xcode-select --install` and click **Install** (Step 2).

### `zsh: command not found: python`

On a Mac, type `python3`. Only inside an active `.venv` does `python` work too.

### `python3 --version` shows `Python 3.9.6`

Quit the Terminal with **Cmd + Q** and open it again. If it does not help, see the end of Step 3.

### `fatal: destination path 'PicsartAI2_5' already exists`

You already cloned the course. Do not clone again. Run `cd ~/Projects/PicsartAI2_5`, then `git pull`.

### `fatal: not a git repository`

You are in the wrong folder. Run `cd ~/Projects/PicsartAI2_5` and try again.

### `error: externally-managed-environment` (when you use pip)

The environment is not active. Run `source .venv/bin/activate`, check that you see `(.venv)`, then run the command again.

### `ModuleNotFoundError: No module named 'pandas'` (in a notebook)

The notebook uses the wrong kernel. Click the kernel name in the top-right corner and choose **.venv** (Step 11). If it still fails, repeat Step 9.

### No .venv in the kernel list

Check that you opened the **whole PicsartAI2_5 folder** (Step 7) and that the `.venv` folder is in the Explorer. Then quit VS Code (**Cmd + Q**) and open it again.

### "Running cells requires the ipykernel package"

Click **Install**. Or repeat Step 9.

### `FileNotFoundError: ... data/...csv`

Your notebook is not in the project folder. In the Explorer, drag the notebook into the project folder, next to the `data` folder.

### `git pull` says "Your local changes ... would be overwritten"

You changed a course file. Run `git stash`, then `git pull` again. `git stash` puts your changes to the course files aside. Your own new notebooks are not touched.

### The Terminal does not react

Wait: an install can take a few minutes. To stop a command, press **Ctrl + C**.

### Still stuck?

Take a screenshot of the error (**Cmd + Shift + 4**, then drag over the area) and send it to your TA in the course chat. Write which step you are on.

## Final checklist

- [ ] `git --version` shows a version
- [ ] `python3 --version` shows 3.14 or newer
- [ ] VS Code is in Applications, with the **Python** and **Jupyter** extensions
- [ ] The course is in `~/Projects/PicsartAI2_5` and opens in VS Code
- [ ] The `.venv` folder exists, and the Terminal prompt shows `(.venv)`
- [ ] `setup_test.ipynb` shows **It works!** with the **.venv** kernel
