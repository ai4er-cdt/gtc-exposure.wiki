## Resources

#### [Video Tutorials](https://drive.google.com/drive/folders/1Za3fC1hcDeWijteWrzE27-D5zrjIb0l_?usp=sharing)

* [The AI4ER JASMIN wiki resource page](https://github.com/ai4er-cdt/resources/wiki/JASMIN)
* [Convenient SSH access to Jasmin](https://github.com/ai4er-cdt/resources/wiki/Convenient-SSH-access-to-Jasmin)
* [Jasmin Workshop Exercises](https://github.com/cedadev/jasmin-workshop)
* [Login help](https://help.jasmin.ac.uk/article/187-login)
* The path for the AI4ER GWS is ```/gws/nopw/j04/ai4er```. Members of the UNIX group gws_ai4er have access. 
* [Jasmin Notebook Server](https://help.jasmin.ac.uk/article/4851-jasmin-notebook-service)
* [Running a batch script on LOTUS](https://github.com/cedadev/jasmin-workshop/blob/master/exercises/ex05/doc/jwex05_batch_run_script_on_LOTUS.pdf)


## To run the ```descarteslabs``` package in the Jupyter Notebook Server on Jasmin
* Ensure the ```activate_venv.py``` script is in the directory of the notebook, or in a directory you can point to, and run ```import activate_venv``` before the notebook.
* This can be found in the ```jasmin``` branch under ```/gtc-exposure/notebook/descartes_labs```- [see here](https://github.com/ai4er-cdt/gtc-exposure/tree/jasmin/notebooks/descartes_labs).
* First run the ```01_initial_setup.ipynb``` to first authenticate your descartes_labs credentials- you only need to do this once.
* Then you can use the packages in ```02_getting_started.ipynb``` and any other notebook again by first running ```import activate_venv``` before the imports of your notebook