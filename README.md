# PY_ISK
A Python language interphase for ISK (Invasive species screening kits)

I've converted the ISK v3.0.3 workbook to Python: a scoring engine, a command-line tool and a Streamlit web app (English only). The scores match the workbook's own formulas: 300 random screenings, 400 outcome cases and 100 confidence cases all give the same results as the original sheets. Formulas were recalculated in LibreOffice Calc.

What it does: Scoring: the 55 questions, the climate-match multiplier, BRA and BRA+CCA scores, section and sector sub-scores, and confidence factors.
Outcomes: Low, Medium or High, averaged across assessors of the same taxon. Thresholds are set per risk assessment area × category: manually, from the published per-category value, or from an ROC calibration.
Files: it opens and saves databases in the same layout the Excel tool uses, so files should work in both. I couldn't test that directly in Excel, so open one Python-saved file in the Excel tool before relying on it.
Web app: tabs for the screening list (new, replicate, delete), details, question-by-question answering with guidance, thresholds and ROC, risk summary, per-screening report, and merging two databases.

Not ported:

Other interface languages.
The online taxonomy look-ups (WoRMS, GBIF and others).
Importing v1/v2 databases. Convert those once in the Excel tool first.
PDF output. Reports come out as .xlsx.

One deliberate difference: in Excel, a taxon group that has a threshold but no complete screening could be labelled "High" by mistake. Here it shows "-".

## For windows users

Download the Isk python file that is currently zipped in the PY folder in this repository

1. Install Python (one time)

Download Python 3.12 or newer from python.org/downloads.
In the installer, tick "Add python.exe to PATH" at the bottom of the first screen before clicking Install. This is the step people most often miss.
To check it worked, open a new Command Prompt and type python --version. You should see something like Python 3.12.x. You might not have to do this step. It can run
on Pythn 2.14.x. and iva also tried it on 2.15.x with no issues.

2. Unzip the project
Right-click isk_python.zip, choose Extract All, and put it somewhere simple such as C:\ISK\isk_python.

3. Install the libraries (one time)

cd C:\ISK\isk_python
python -m pip install -r requirements.txt

This downloads openpyxl, pandas and Streamlit, so you need internet access for this step only.

4. Start the app (every time)

cd C:\ISK\isk_python
python -m streamlit run app.py

Your web browser opens on http://localhost:8501 with the app. Keep the black command window open while you work, and close it (or press Ctrl+C) to stop the app. Everything runs on your own computer, and nothing goes to the internet.

Optional: the command-line tool (run from the same folder):

python -m isk summary "C:\path\to\your database.xlsx"
python -m isk risk "C:\path\to\your database.xlsx" -o risk_summary.xlsx

If something goes wrong

"python is not recognized": Python isn't on PATH. Re-run the installer, choose Modify, and tick "Add Python to environment variables". Or type py instead of python.
"streamlit is not recognized": use python -m streamlit run app.py exactly as written above.

Windows Firewall prompt on first start: clicking Allow or Cancel both work, because the app only talks to your own computer.

There is also an isk.bat file so you dont have to run the command file constantly.

To use it:

Install Python once, ticking "Add python.exe to PATH" in the installer.

The first time, it installs the libraries it needs, which takes a minute or two and needs internet. After that it starts straight away.
Your browser opens the app. Keep the black window open while you work, and close it to stop ISK.
If Python isn't installed, or the library install fails, the window shows a message saying what to do instead of closing.

Tips:

Keep ISK.bat inside the isk_python folder, because it looks for the app files next to it.
For a desktop shortcut, right-click ISK.bat, choose Send to → Desktop (create shortcut), and rename the shortcut if you like.
Windows may show a blue "Windows protected your PC" warning the first time, because the file was downloaded. Click More info → Run anyway.


## For Mac users

Install Python 3.13 from python.org, then double-click "Install Certificates.command" in the Python folder it opens.
Unzip the new isk_python.zip and double-click ISK.command.
The first time, macOS will probably block it ("cannot be opened because it is from an unidentified developer"). To get past this:
Right-click (or Control-click) ISK.command and choose Open, then Open again.
On newer macOS versions, if there's no Open button: go to System Settings → Privacy & Security, scroll down, and click Open Anyway next to the ISK.command message.
You only need to do this once.
The first run installs the libraries (needs internet). After that, a Terminal window opens and the app starts in your browser. Keep that window open while you work, and close it to stop ISK.

ISK.command picks Python 3.13 or 3.12 if they're installed, which avoids the library problems that very new versions can have. If Python is missing or the install fails, the window shows a message saying what to do instead of closing.


If double-clicking does nothing or says "permission denied": some unzip tools drop the setting that lets the file run. To fix it, open Terminal and run:
chmod +x ~/Documents/isk_python/ISK.command
Change the path if you put the folder somewhere else.
