## Introduction
Our Python project, which is currently under development  by Devin Tamayo, is available from this github repository.  To make the best use of his work, you should use [Jupyter](http://jupyter.org/) to run it.  This guide covers the following steps.

1. Getting [GitHub Desktop](https://desktop.github.com/) installed, so you can access our source code.
2. Getting our [source code](https://github.com/wjladams/youth-isahp).
3. Installing [anaconda](https://www.continuum.io/downloads), to get Jupyter and Python in one step.
4. Running Jupyter
5. Opening and executing our Tutorial Jupyter notebook.
6. A few Jupyter Basics

## 1. Installing Github Desktop
Git is a distributed source code version management system, developed by Linus Torvalds for maintaining the Linux kernel source code.  More information about it can be found at the [wikipedia git page](https://en.wikipedia.org/wiki/Git_(software)).

[Github](https://github.com/) is website that freely hosts public git repositories (if you want to have a private repository, i.e. something the world cannot view, then you have to pay for the service, although it is very reasonably priced).  [Github Desktop](https://desktop.github.com/) is open source desktop software provided free of charge by github to allow folks to access git repositories.  In other words, you need only download and install [Github Desktop](https://desktop.github.com/) and you can immediately access and participate in any git repository (including all of the publicly available git repositories on github).

The steps to install it are:

1. Go to [Github Desktop](https://desktop.github.com/)
2. Select the download link.
3. Install as you would any other software for your operating system.

#### Ubuntu / Other Linux Systems
If you are running Ubuntu or another Linux based operating system, your package manager will have a command line git client available.  In addition there are several gui's available for Linux based operating systems, including [git-cola](https://git-cola.github.io/) and [SmartGit](http://www.syntevo.com/smartgit/).  If you have any questions about setting this up, please contact either youth@isahp.org, or go to our google group, [isahp2016 google group](https://groups.google.com/forum/#!forum/isahp2016youth).

## 2. Getting our source code
Once you have Github Desktop installed, getting our source code is easy.

1. Go to <https://github.com/wjladams/youth-isahp>
2. In the upper right corner you see

    ![clone](github.clone.png)

    Click on the first icon, and it will clone on your machine, and create a directory called _youth-isahp_. 

## 3. Installing anaconda
[Anaconda](https://www.continuum.io/downloads) is a distribution of the [Python](https://www.python.org/) programming language, that includes several libraries and tools with it, e.g.: [SciPy](https://www.scipy.org/) the scientific python library, [NumPy](http://www.numpy.org/) the python library for many numerical/mathematical calculations, and [Jupyter](http://jupyter.org/) a notebook based user interface to writing python code.  By simply installing anaconda you get access to all of these tools.

To install, simply go to [Anaconda](https://www.continuum.io/downloads) and download/install the ___Anaconda Python 2.7___.  Our code may work with Python 3.5, but it has not been tested!  

Just to reiterate, install the Python ___2.7___ version of anaconda.

## 4. Running Jupyter
Once you have Anaconda installed, can run Jupyter by doing:

1. Run the ___Launcher___ application that was installed as part of Anaconda.
2. That will bring up a window with several things you can launch, click "Launch" by the "Notebook" option.
3. This will bring up a file browser in a webpage.  That is how Jupyter runs, inside your browser.  Using the file you navigate to the .ipynb file you wish to open, and click it.

## 5. Running our Tutorial
After you have Jupyter launched:

1. Use the file browser in the Jupyter starting webpage to navigate to the directory you saved _youth-isahp_ at in step 2.  2. In there is a _Python_ directory, go there.
3. Finally select _Tutorial.ipynb_ to launch the tutorial notebook.
4. To execute cells in a Jupyter notebook, click on the cell and press _Shift-Enter_.

## 6. A few Jupyter Basics
Jupyter is a notebook based interface to Python (and other languages as well).  That means that there are cells where you type in python code, and when you execute a cell, by pressing _Shift-Enter_, the result is shown just below the cell.  It is very similar to Mathematica or Maple in how you use it.  Here are a few common things you may want to do:

1. To add a cell, simply choose the _Insert_ menu item, and either add cell above/below.
2. To delete a cell, simply click the cell, and choose _Edit_, _Cut Cells_.
3. To execute a cell, click the cell and press _Shift-Enter_.
4. Execute every cell in a notebook, choose _Cell_, _Run All_.
5. To make a text cell, choose the cell, and just below the _File_, etc. menu is a bar of shortcut commands.  Around the middle of that bar is a dropdown that is probably on _Code_, select it and choose _Markdown_ instead.
6. To edit a text cell, double click it.
7. To render a text cell, select it and press _Shift-Enter_, i.e. to make it look pretty.