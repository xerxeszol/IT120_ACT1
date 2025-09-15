git config --global --unset credential.helper
mkdir Zoleta_IT120_Act1
cd Zoleta_IT120_Act1
touch profile.txt
touch education.txt
touch background.txt
touch readme.txt
touch test.py
git init
git add .
git commit -m "Added files."
git branch Zoleta_B1
git branch ZOleta_B2
git branch ZOleta_B3
git branch ZOleta_B4
git status
git checkout Zoleta_B2
git status
git add education.txt
git commit -m "Files Added"
git checkout Zoleta_B3
git rm test.py
git commit -m "Files Updated."
git status
git add background.txt
git commit -m "Added Files."
git checkout Zoleta_B4
git rm test.py
git commit -m "File Removed."