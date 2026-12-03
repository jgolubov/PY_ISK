# PY_ISK
A Python language interphase for ISK (Invasive species screening kits)
The system is an adaptation of the AISk screening tool developed by Vilizzi (2026) in Python programming language with a web based GUI. As the original version is system locked (only runs on windoze with Excel and a windoze specific VBA requirements) it was impossible to be used in other environments (MAC and Linux distributions) which severely limited its use. If used please refer to the original citation (see below) and references. This version in Python is solely for educational purposes for students to practice the questions without having the dependency on a specific system requirement. 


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



## Citation

# HOW TO CITE

Invasiveness Screening Kit v3  
Release 3.0.5

## Recommended software citation

Vilizzi, L. 2026. Invasiveness Screening Kit v3: integrated platform for AS-ISK, TAS-ISK and TPS-ISK. Zenodo. https://doi.org/10.5281/zenodo.20414051

## Short in-text citation

Vilizzi (2026)

## Suggested wording

Screenings were conducted using the Invasiveness Screening Kit v3.0.5 (Vilizzi, 2026).

## Suggested acknowledgement

The development of ISK v3 was supported by the Regional Organization for the Protection of the Marine Environment (ROPME), Kuwait, under Phase II of the ROPME programme.

## Associated organisations

Regional Organization for the Protection of the Marine Environment (ROPME)  
Kuwait City, Kuwait

and

University of Lodz  
Faculty of Biology and Environmental Protection  
Department of Ecology and Vertebrate Zoology  
Lodz, Poland

## Related methodological citations

Users should also cite the relevant ISK methodological publications depending on the toolkit used and the context of application.

For AS-ISK applications, cite the AS-ISK methodological publications:  
Copp et al. 2016, 2021; Vilizzi et al. 2025

For TAS-ISK applications, cite the TAS-ISK methodological publications:  
Vilizzi et al. 2022c, 2025

For TPS-ISK applications, cite the TPS-ISK methodological publications:  
Vilizzi et al. 2024, 2025

For ROC-based threshold calibration and interpretation, cite the relevant ISK calibration protocol publications:  
Vilizzi and Piria 2022; Vilizzi et al. 2022a,b

## Dataset citation for built-in ROC calibration

When using the built-in ROC curve computation engine with the global a priori categorization dataset, cite the associated dataset:

Vilizzi, L. 2026. A global dataset of taxa to support calibration of invasion risk screening applications. Zenodo. https://doi.org/10.5281/zenodo.19240779

## Notes on Release 3.0.5

ISK v3.0.5 is a maintenance release. It fixes the immediate refresh of BRA and BRA+CCA risk outcomes after setting or clearing thresholds in the Threshold page. No changes were made to the ISK v3 database structure, AS-ISK, TAS-ISK or TPS-ISK scoring logic, or threshold calculation and interpretation logic.

Existing ISK v3 databases remain compatible with Release 3.0.5.

## References

Copp G.H., Vilizzi L., Tidbury H., Stebbing P.D., Tarkan A.S., Miossec L., Goulletquer P. 2016. Development of a generic decision-support tool for identifying potentially invasive aquatic taxa: AS-ISK. Management of Biological Invasions 7: 343–350. https://doi.org/10.3391/mbi.2016.7.4.04

Copp G.H., Vilizzi L., Wei H., Li S., Piria M., Al-Faisal A.J., Almeida D., Atique U., Al-Wazzan Z., Bakiu R., Bašić T., Bui T.D., Canning-Clode J., Castro N., Chaichana R., Çoker T., Dashinov D., Ekmekçi F.G., Erős T., Ferincz Á., Ferreira T., Giannetto D., Gilles A.S. Jr, Głowacki Ł., Goulletquer P., Interesova E., Iqbal S., Jakubčinová K., Kanongdate K., Kim J.-E., Kopecký O., Kostov V., Koutsikos N., Kozic S., Kristan P., Kurita Y., Lee H.-G., Leuven R.S.E.W., Lipinskaya T., Lukas J., Marchini A., González Martínez A.I., Masson L., Memedemin D., Moghaddas S.D., Monteiro J., Mumladze L., Naddafi R., Năvodaru I., Olsson K.H., Onikura N., Paganelli P., Pavia R.T. Jr, Perdikaris C., Pickholz R., Pietraszewski D., Povž M., Preda C., Ristovska M., Rosíková K., Santos J.M., Semenchenko V., Senanan W., Simonović P., Smeti E., Števove B., Švolíková K., Ta K.A.T., Tarkan A.S., Top N., Tricarico E., Uzunova E., Vardakas L., Verreyken H., Zięba G., Mendoza R. 2021. Speaking their language: development of a multilingual decision-support tool for communicating invasive species risks to decision makers and stakeholders. Environmental Modelling & Software 135: article 104900. https://doi.org/10.1016/j.envsoft.2020.104900

Vilizzi L., Piria M. 2022. Providing scientifically defensible evidence and correct calibrated thresholds for risk screening non-native species with second-generation Weed Risk Assessment-type decision-support tools. Journal of Vertebrate Biology 71: article 22047. https://doi.org/10.25225/jvb.22047

Vilizzi L., Hill J.E., Piria M., Copp G.H. 2022a. A protocol for screening potentially invasive non-native species using Weed Risk Assessment-type decision-support tools. Science of the Total Environment 832: article 154966. https://doi.org/10.1016/j.scitotenv.2022.154966

Vilizzi L., Piria M., Copp G.H. 2022b. Which calibrated threshold is appropriate for ranking non-native species using scores generated by WRA-type screening toolkits that assess risks under both current and future climate conditions? Management of Biological Invasions 13: 593–608. https://doi.org/10.3391/mbi.2022.13.4.01

Vilizzi L., Piria M., Pietraszewski D., Kopecký O., Špelić I., Radočaj T., Šprem N., Ta K.A.T., Tarkan A.S., Weiperth A., Yoğurtçuoğlu B., Candan O., Herczeg G., Killi N., Lemić D., Szajbert B., Almeida D., Al-Wazzan Z., Atique U., Bakiu R., Chaichana R., Dashinov D., Ferincz Á., Flieller G., Gilles A.S. Jr, Goulletquer Ph., Interesova E., Iqbal S., Koyama A., Kristan P., Li S., Lukas J., Moghaddas S.D., Monteiro J.G., Mumladze L., Olsson K.H., Paganelli D., Perdikaris C., Pickholtz R., Preda C., Ristovska M., Slovák Švolíková K., Števove B., Uzunova E., Vardakas L., Verreycken H., Wei H., Zięba G. 2022c. Development and application of a multilingual electronic decision-support tool for risk screening non-native terrestrial animals under current and future climate conditions. NeoBiota 76: 211–236. https://doi.org/10.3897/neobiota.76.84268

Vilizzi L., Piria M., Pietraszewski D., Giannetto D., Flory S.L., Herczeg G., Baş Sermenli H., Britvec M., Jukoniene I., Petrulaitis L., Vitasović-Kosić I., Almeida D., Al-Wazzan Z., Bakiu R., Boggero A., Chaichana R., Dashinov D., De Zoysa M., Gilles A.S. Jr, Goulletquer P., Interesova E., Kopecký O., Koutsikos N., Koyama A., Kristan P., Li S., Lukas J., Moghaddas S.D., Monteiro J.G., Mumladze L., Oh C., Olsson K.H., Pavia R.T. Jr, Perdikaris C., Pickholtz R., Preda C., Ristovska M., Slovák Švolíková K., Števove B., Ta K.A.T., Uzunova E., Vardakas L., Verreycken H., Wei H., Yoğurtçuoğlu B., Ferincz Á., Kirkendall L., Marszał L., Paganelli D., Stojchevska C., Tarkan A.S., Yazlık A. 2024. Development and application of a second-generation multilingual tool for invasion risk screening of non-native terrestrial plants. Science of the Total Environment 917: article 170475. https://doi.org/10.1016/j.scitotenv.2024.170475

Vilizzi L., Piria M., Herczeg G., Almeida D., Al-Wazzan Z., Bakiu R., Boggero A., Chaichana R., Dashinov D., De Zoysa M., Gilles A.S. Jr, Goulletquer P., Interesova E., Kopecký O., Koutsikos N., Koyama A., Kristan P., Li S., Lukas J., Moghaddas S.D., Monteiro J.G., Mumladze L., Oh C., Olsson K.H., Pavia R.T. Jr, Perdikaris C., Pickholtz R., Preda C., Ristovska M., Slovák Švolíková K., Števove B., Ta K.A.T., Uzunova E., Vardakas L., Verreycken H., Wei H., Yoğurtçuoğlu B., Giannetto D., Pietraszewski D. 2025. Questionnaire improvements in second-generation, multilingual decision support tools for invasion risk screening of non-native taxa. Management of Biological Invasions 16: 33–44. https://doi.org/10.3391/mbi.2025.16.1.03







