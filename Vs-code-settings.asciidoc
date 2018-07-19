# Vs code setting , first time set up


Vscode Setup Ubuntu
-----------------------
sudo add-apt-repository ppa:deadsnakes/ppa 
sudo apt-get update 
sudo apt install python3.6-dev
sudo apt install python3.6-venv
wget https://bootstrap.pypa.io/get-pip.py
sudo python3.6 get-pip.py
sudo update-alternatives --install /usr/bin/python python /usr/bin/python3.6 20
sudo update-alternatives --install /usr/bin/python python /usr/bin/python2.7 10
update-alternatives --config python
----Choose python3.6 from the list, ignore if already selected

Create a folder to workon and follow the below setps to install virtual env
cd to the newly created folder and run the below command
python -m venv ".venv"

From Vscode open folder select the newly created folder or right click on the folder and select open with vscode


User Settings Json
-------------------
{
   // Provider for formatting. Possible options include 'autopep8' and 'yapf'.
  "python.formatting.provider": "black",

  // Format the document upon saving.
  "[python]":{
      "editor.formatOnSave":true
  },  

  // Configure glob patterns for excluding files and folders.
  "files.exclude": {
      // defaults
      "**/.git": true,
      "**/.svn": true,
      "**/.hg": true,
      "**/CVS": true,
      "**/.DS_Store": true,

      // Python
      "**/__pycache__": true,
      "**/*.pyc": true,
      ".venv": true,
      "venv": true,
      ".env": true,


      // domino data labs
      "**/.dominokeep": true,
      "**/.dominoignore": true,
      "**/.dominoresults": true,
      "domino.log": true,
      "dominostats.json": true,
      ".domino": true
},
"git.autofetch": true
}