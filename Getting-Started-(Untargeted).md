Here is a quick guide to help you get started on El-Maven if you do not have a reference compound file:  

### 1. Installation  

El-Maven is available for Windows, Linux and Mac users. Follow the instruction manual linked below to download and set up El-Maven on your machine.  
Install on [Windows](https://elucidatainc.github.io/ElMaven/main/2016/02/12/windows-installation.html)
Install on [Ubuntu](https://elucidatainc.github.io/ElMaven/main/2016/02/12/ubuntu-installation.html)
Install on [Mac]()  

### 2. Launch Application  
  
Double-click the El-Maven icon on your Desktop or select it from the Start menu. This will open two windows:  

![](http://i63.tinypic.com/s488z6.png "The application window")  
*Application window*  

![](http://i66.tinypic.com/dc3q5c.png "The log window")  
*Log window*  

You will work with the application window which has five main components- menu Bar on the top, toolbar on the top, toolbar on the right, loading window on the left and workspace in the middle. Tables and plot will be displayed at the bottom once created.  

### 3. Load sample files  

For the purpose of this guide, you can download the test data provided [here](http://genomics-pubs.princeton.edu/mzroll/datasets/exampleProject.zip) and unzip the folder.  

![](http://i63.tinypic.com/v8k3nq.png "Load sample")  

Click on 'Load Samples|Projects|Peaks' option in the File menu. Navigate to the folder containing test data, select all .mzXML files and click 'Open'. A loading bar displays the progress in the right hand corner.  

![](http://i65.tinypic.com/9rofbp.png "Sample Panel")  

When the samples have been loaded, you should see a sample panel on the left side. If it is not displayed automatically, click on the 'Show Samples Widget' button on the toolbar. El-Maven automatically assigns a color to every sample. You can select/deselect any sample(s) by clicking the checkbox on the left of the sample file name.  

### 4. Feature Detection  

Peak-feature detection can be performed by clicking on the 'Peaks' button in the top tool bar which will open the settings dialog.  

![](http://i66.tinypic.com/5vcdvm.png "Peak detection settings")  

Fill in the settings for peak detection like shown. Select the checkbox beside 'Automated Feature Detection' and click on the 'Auto Detect and Ignore Isotopes' button as isotope peak detection will not be covered in this tutorial.  

![](http://i67.tinypic.com/axh05e.png "EIC processing settings")  

Move to the 'EIC Processing and Filtering' tab and click on the 'Load Model' button to load the .model file provided with the test dataset. The other options will be explained in detail in future tutorials. Finally, click on 'Find Peaks' button.  

![](http://i68.tinypic.com/359fxo9.png "Chromatogram and peak data table")  

This will display the extracted ion chromatogram (EIC) with peaks marked by empty circles and a table at the bottom with observed mass/charge (m/z) values, number of peaks etc for different m/z-retention time pairs present across samples.  

### 5. Peak grouping  

![](http://i68.tinypic.com/2qmg45i.png "Peak grouping")  

You can go through the m/z-retention time pairs in the peak data table and mark the correctly annotated peaks as 'good' peaks and all misannotated peaks into 'bad' peaks using the options above the table header.  

### 6. Exporting the data  

![](http://i65.tinypic.com/2r4h2lu.png)  

There are multiple options for exporting the data. The first highlighted button is 'Generate PDF report' to export the EICs of selected components. The second button is 'Export Groups to Spreadsheet(.csv)' to export the table in Comma Separated Value (CSV) format. This feature provides you the option to export all the data, only the selected data or to export a certain group of data (good/bad) like shown below.  

![](http://i64.tinypic.com/21ewzz9.png "Export to CSV")  

The last button is the 'Export EICs to Json(.json)' button to export the EICs in Json format.

Now that you are familiar with the basic features of the software, we will advise you to go through the more detailed tutorials on processing LC/MS data [with isotope labeling]() and [without isotope labeling](). 