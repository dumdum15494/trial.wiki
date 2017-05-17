Here is a quick guide to help you get started on El-Maven:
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

![](http://i63.tinypic.com/2rwaus1.png "Load sample")  

Click on 'Load Samples|Projects|Peaks' option in the File menu. Navigate to the folder containing test data, select all .mzXML files and click 'Open'. A loading bar displays the progress in the right hand corner.  

![](http://i66.tinypic.com/2m43nzn.png "Sample Panel")  

When the samples have been loaded, you should see a sample panel on the left side. If it is not displayed automatically, click on the 'Show Samples Widget' button on the toolbar. El-Maven automatically assigns a color to every sample. You can select/deselect any sample(s) by clicking the checkbox on the left of the sample file name.  

### 4. Load reference file  

Reference file contains a list of metabolites with known mass/charge ratio and retention time. You can download a test file [here]()  

![](http://i63.tinypic.com/2i6oopv.png "Load reference")  

Click on 'Load Compound List' option in the File menu. You should be taken to the El-Maven folder in 'Program Files' or you can navigate to the folder. Select the downloaded file and click 'Open'.  

![](http://i66.tinypic.com/1jlsa1.png "Compounds Panel")  

When the list has been loaded, you should see a compounds tab beside the samples panel on the left side. Clicking the tab will display the compounds and their corresponding values for mass/charge and retention time.  

### 5. Feature Detection  

Peak-feature detection can be performed by clicking on the 'Peaks' button in the top tool bar.  

![](http://i67.tinypic.com/357gk6r.png "User settings")  

Fill in the User settings for peak detection like shown. Select the checkbox beside 'Compound Database Search' and select the current reference file name from the drop down menu. Move to the 'EIC Processing and Filtering' tab and click on the 'Load Model' button to load the .model file provided with the test dataset. The other options will be explained in detail in future tutorials. Finally, click on 'Find Peaks' button.  

![](http://i64.tinypic.com/1q4y0l.png "Chromatogram and peak data table")  

This will display the extracted ion chromatogram (EIC) with peaks marked by empty circles and a table at the bottom with expected and observed mass/charge (m/z) values, number of peaks etc for different compounds present in the samples.  

### 6. Peak grouping  

![](http://i67.tinypic.com/344r0pc.png "Peak grouping")  

Study the EIC to analyze peak quality. An experienced user can group the peaks into 'good' and 'bad' peaks based on the shape of the EIC.  

### 7. Exporting the data  

There are multiple options for exporting the data. First is to export the EICs of selected components by clicking on the 'Generate PDF report' button above the table header as shown below.

![](http://i64.tinypic.com/1jx3j5.png "Generate PDF report")  

Second is to export the table in Comma Separated Value (CSV) format by clicking the 'Export Groups to Spreadsheet(.csv)' button above the table header. This feature provides you the option to export all the data, only the selected data or to export a certain group of data (good/bad).  

![](http://i64.tinypic.com/21ewzz9.png "Export to CSV")  

The last option is to export the EICs in .json format by clicking on the 'Export EICs to Json(.json)' button above the table header.  

Now that you are familiar with the basic features of the software, we will advise you to go through the more detailed tutorials on processing LC/MS data with and without isotope labeling. 