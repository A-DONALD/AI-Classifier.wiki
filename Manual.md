When you launch the project for the first time, the program will take time to create templates for later use, and store them in an appropriate folder in the project's app directory.
As a reminder, to launch the project, it will be necessary to **install the project's dependencies beforehand**.
Of course, you'll need a python interpreter to run any python code, and you can refer to the [Online docs](https://www.python.org/downloads/) for installation and configuration if you haven't already.
to install the dependency and launch the project, you need to open a shell on the directory of the project
_C:/path/to/you/project/AI-CLassifier_ and execute the commands: 

```
pip install -r requirements.txt
```
and
```
python run.py
```

once you've run the project, you'll see the GUI interface appear after a while, where you'll be asked to choose the classifier you want to use, you'll have a field in which to write the text and you'll press the "launch the classification" button, which will immediately display the label of the text you've entered.