## Software

SCiLS Lab 2016b

## Steps

1. From the splash screen of SCiLS Lab2016b select ‘New’
<br/>![](images/scils-splash-screen.png)
2. Select FT-ICR as the dataset type
<br/>![](images/scils-instrument-selection.png)
3. Click on the ‘+’ icon to add a dataset and locate the .mis file
4. Check if the data has been acquired with on-the-fly centroid detection. If this is the case, there must be a file called ‘peaks.sqlite’ within the `.d` folder of the dataset.
5. Follow the [instructions below](#obtaining-peak-list-data) to obtain peak list data
6. In the ‘Objects’ tab of the data pane, click the export symbol  of the region to be exported and select ‘Export to METASPACE’.
<br/>![](images/scils-imzml-export.png)
  1. The ‘Export Spectra to imzML’ dialog opens. Open the ‘Restrict Spectra to m/z intervals’ drop-down menu and select the peak list from the previous step.
<br/>![](images/scils-intervals-dropdown.png)
  2. Select the normalization method of your spectra from the first drop-down box. 
  3. Click the `OK` button. A file selection dialog appears. Browse to the location where you want to save the imzML files and enter a filename.
  4. Press `Save` to begin the export. A progress bar appears showing you the current progress of the export operation. When it disappears the export is finished.

## Obtaining peak list data

### Data *with* on-the-fly centroid detection

When importing the dataset into SCiLS Lab ensure that the ‘Use peak list data’ option is chosen and continue to follow the instructions to save a .sl file. Once completed, open the newly created .sl file.
<br/>![](images/scils-preference-dialog.png)

### Data *without* on-the-fly centroid detection

#### This method is still undergoing testing - contact palmer@embl.de if you have any issues 

1. Export the overview spectra to CSV
<br/>![](images/scils-export-overview.png)
2. Open our [helper web application](https://spatialmetabolomics.github.io/centroidize/) in a new tab and select the overview spectrum CSV file. You'll be guided how to get a peak list.




