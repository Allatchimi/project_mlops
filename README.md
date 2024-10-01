installer les dependances

```bash
pip3 install -r requirements.txt

```

```bash
git init
```

```bash
dvc init
```

```bash
dvc add data_given/winequality.csv 
```

```bash
git add .
```

```bash
git commit -m "premier commit"
```

### To track the changes with git, run:

```bash
git add data_given/.gitignore data_given/winequality.csv.dvc
```

Si vous insistez pour utiliser pip dans ce contexte, vous pouvez contourner la gestion externe en ajoutant l'option --break-system-packages 

```bash
sudo pip install pyyaml --break-system-packages
```

 setup commands

```bash
pip install e
```

build your own package

```bash
python setup.py sdist bdist wheel
```
