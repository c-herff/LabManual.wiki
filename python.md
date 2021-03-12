# Python

A good and easy way to install python environments is [Anaconda](anaconda.com/products/individual).

This includes jupyter notebooks and a full python distribution.
There is a lot of good python IDEs. Christian and Maarten use Visual Studio Code ( https://code.visualstudio.com/ ).

Collection of python tutorials:
* https://www.codecademy.com/learn/learn-python-3

* [Python Data Science Handbook](https://jakevdp.github.io/PythonDataScienceHandbook/), by Jake vd Plas, organised in Jupiter notebooks.

*  Case Studies in Neural Data Analysis
https://elifesciences.org/labs/f779833b/python-for-the-practicing-neuroscientist-an-online-educational-resource

* Simple GUIs with TKinter https://realpython.com/python-gui-tkinter/

### Data visualization
Visualizing your results and data is absolutely crucial for scientific progress. 
* [Matplotlib](https://matplotlib.org/) can create beautiful figures in python.
* [Fundamentals of data visualization](https://clauswilke.com/dataviz/index.html) is a very good read.

### Version control
Version control is a really good idea. We use git.

Here are a few resources
* https://swcarpentry.github.io/git-novice/
* https://eglerean.wordpress.com/2016/04/19/git-in-10-minutes/
* https://docs.github.com/en/free-pro-team@latest/github/importing-your-projects-to-github/adding-an-existing-project-to-github-using-the-command-line

## Environments management

If you are working on several projects, it is advisable to manage your software. You can do this easily by creating environments for every project. 
Imagine the following (#true story): 
- you do analysis Jan 2021, you submit this paper in May, June, August, and October 2021. (In July 2021 you updated all your python/conda packages)
- In Jan 2022 you are asked by a reviewer to repeat an analysis with a small difference, or you need to adjust that legend or axis in that figure. BUT, you updated your python/numpy/pandas and are getting different results! 
- Now, you have to search which packages you used in Jan 2021, and re-install/downgrade all your packages again.

So, use environments.
Here are some explanations about it: https://docs.conda.io/projects/conda/en/latest/commands/create.html, https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html.

And example code (it is that easy):

**To create an environment** (via conda), Mac-users go to Terminal and type:

`conda create --prefix /Users/jeroenhabets/Research/DBS_PREDICT/n322_multicenter/env python=3.7.3 pandas==0.24.0  scipy==1.3.0  numpy==1.16.4 matplotlib==3.1.0 statsmodels seaborn`

In this case, the folders until n322_multicenter are existing, the folder 'env' will be created by conda. The packages are installed in the latest available version in conda, or in the version you specified. 

**To start working in this environment** you command: 

`conda activate /Users/jeroenhabets/Research/DBS_PREDICT/n322_multicenter/env`

**To end working in the environment**, you command: 

`conda deactivate`.

