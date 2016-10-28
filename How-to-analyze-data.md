```
Page under construction (:
```

# Finished running FED experiments? Now what?
Since feeding behavior typically occurs in bouts, a huge advantage of FED is the ability to record temporally informative instances of pellet retrieval in a home cage environment with minimal human interaction. Users can not only calculate gross measurements in feeding (light vs. dark cycle), but also analyze feeding microstructure such as number of meals and meal sizes. We have provided open-source [Python scripts](https://github.com/KravitzLab/FED/tree/master/FED-Python-scripts) with instructions to help get you started!

## What your data output looks like  
1. Once the experiment is completed, create a folder and place all CSV files to be analyzed. An example CSV file may look like the one below:  
<img src="https://github.com/KravitzLab/FED/blob/master/doc/photos/DataSample.PNG" height="200">

## Running Python in Anaconda
1. [Download](https://www.continuum.io/downloads) the Anaconda platform to run the Python scripts.  
<img src="https://github.com/KravitzLab/FED/blob/master/doc/photos/Anaconda_download.PNG" height="200">  
*Note: the provided Python scripts have been optimized for Python 3.5. Other versions may work, but will likely need some tweaking.*  
1. Once installed, launch Spyder to open the interactive Python development environment.  
<img src="https://github.com/KravitzLab/FED/blob/master/doc/photos/Spyderlogo.PNG" height="200">
1. Open one of the provided Python scripts  
<img src="https://github.com/KravitzLab/FED/blob/master/doc/photos/plotmice_screenshot.PNG" height="450">
1. Run the script by pressing the green "Run file" button at the top (or hit F5)  
*Note: if a console error appears (left), make sure an active Python console is running (right).*  
<img src="https://github.com/KravitzLab/FED/blob/master/doc/photos/plotmice_consoleerror.PNG" height="150">
<img src="https://github.com/KravitzLab/FED/blob/master/doc/photos/plotmice_activeconsole.PNG" height="150">  
1. A GUI should pop up asking for user input parameters:  
    + <b>Time bin in seconds</b>: bin window for analysis
    + <b>Lights out hour</b>: start of dark cycle (military time)
    + <b>Lights on hour</b>: start of light cycle (military time)
    + <b>Time between meals in sec</b>: max allotted time to be counted within meal
    + <b>Meal in grams</b>: min meal size   
    + <b>Pellet in grams</b>: size of each pellet  
<img src="https://github.com/KravitzLab/FED/blob/master/doc/photos/plotmice_gui.PNG" height="250">
<img src="https://github.com/KravitzLab/FED/blob/master/doc/photos/meals_gui.PNG" height="250">  
1. Entering in desired parameters and hitting OK should result in the option to navigate to the directory where the CSV files are located  
<img src="https://github.com/KravitzLab/FED/blob/master/doc/photos/plotmice_directory.PNG" width="600">
1. Hitting Select Folder will run the analyses on all CSV files located within that file path and generate the figure  
<img src="https://github.com/KravitzLab/FED/blob/master/doc/photos/plotmice_sampleoutput.PNG" width="600"><br>
<img src="https://github.com/KravitzLab/FED/blob/master/doc/photos/meals_sampleoutput.PNG" width="600"><br>
<img src="https://github.com/KravitzLab/FED/blob/master/doc/photos/meal_bars_sampleoutput.PNG" width="600">

