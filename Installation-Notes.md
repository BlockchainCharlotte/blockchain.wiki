Basic installation instruction can be found in the [https://github.com/BlockchainCharlotte/blockchain/blob/master/README.md](README) file. But if you are new to Python, or if you run Windows (and especially if both are true), getting the blockchain running may be a little tricky. This document includes some tips that may help.

## Windows Issues

The biggest issue with running Python apps in Windows usually involves how it was installed. Most reference books  recommend, or assume, that Python is installed in a directory like C:\python. But your installation may be different, probably depending on the Python version. It could be in C:\Program Files, or if installed with a non-administrative account, under your user account folder. For instance, my version was installed in c:\users\joe_000\appdata\local\programs\python\python36-32.

Also, your installation may or may not have updated your systems's PATH environment variable. If it was not updated, then you can still run Python easily enough by using the Start menu, typing `py` in a command shell, or clicking on a python script in Explorer. But most installation instructions assume you will start a command shell, navigate to your project directory, then use pip, virtualenv, or pipenv to install packages. If your path doesn't include the location of these files (in the scripts folder, under the folder that has the python.exe file), they won't run.

Fix this by adding the scripts folder to your PATH variable.

## Virtual Environments

It is recommended that you run applications in a *virtual environment*; that is, a sort of ad hoc copy of Python that only includes the packages you need to run the application. (For our blockchain, those packages include **flask** and **requests**.)

By using a virtual environment, you avoid making any changes to the global set-up of your machine. You also avoid conflicts that can occur if applications depend on different versions of the same packages.

## Running The Blockchain Natively

On the other hand, if you don't run many applications on your machine, or you just installed it, you can get away with running the blockchain app in your native Python environment:

1. Download or clone the repository
2. Open a command shell and navigate to the repo folder.
3. Install the packages needed by the application:
```
pip install flask
pip install requests
```
4. Then you can run the app:
```
python blockchain.py
```
And/or, in Windows:
```
py blockchain.py
```
To run multiple nodes

## Using virtualenv

These days, virtualenv has been superseded by pipenv, which is in some ways easier to use. But you will often encounter references to virtualenv in books, tutorials, and so on.

To create a virtual environment using virtualenv, start a command shell, navigate to your local copy of the blockchain repo, and enter
```
virtualenv env
```
This creates a folder called *env* in your repo; it is where the files needed to support your VM are stored, including a separate of the python executable and the pip installer.

Then, you 'activate' your VM by running the *activate* batch file in the scripts folder under env. In Windows:
```
scripts\activate
```
You know your VM is activated when you see its name (env) in front of your command prompt. Now you can install the flask and requests packages just as described above, but they will exist only within your virtual environment.

## Using pipenv

pipenv is similar to virtualenv, with some key differences:
- the files needed to support the VM are stored in your user folder instead of the repo folder
- the repo folder will now include two files, Pipfile and Pipfile.lock

The Pipfile describes the packages that are needed

## Using Docker

Docker takes a different approach. Instead of running the application in a virtual environment using your own installation of Python, it creates a separate, self-contained image of the application and everything it needs to run. Your machine doesn't even have to have Python installed, and even if it is installed, the Docker image is built from a base copy of Python, stored in a public Docker repository. The application runs off of that copy.

In fact, the docker file included in our git clones the application repository from our repo on github, so it isn't even necessary to clone it first on your machine.

Even so, making this work on a Windows machine is a significant undertaking.

