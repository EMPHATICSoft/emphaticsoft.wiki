# List of documentation and resources

- Overview on FTBF page: https://ftbf.fnal.gov/cerenkov-detectors/
  
- Database of plots of pressure scans made in the past: https://ftbf.fnal.gov/cherenkov_pressure-_scans/
- _Cherenkov Information_ at Projects docdb 4773 https://projects-docdb.fnal.gov/cgi-bin/sso/ShowDocument?docid=4773
  including
    - W.Baker _MTBF Differential Cherenkov Counter_ (2009)
    - T.Tope, _Meson Test Beam Cerenkov Counter Gas and Vacuum System Documentation_ (2007)
    - B.Lang et al., _The Use of Cherenkov Counters at MTEST_ (2004)
    - Excel spreadsheet facilitating calculation 

  Some of the above files can be also found at sharepoint https://web.fnal.gov/experiment/FTBF/Cerenkov%20Information/Forms/AllItems.aspx includes additional information:
  


- C.Perez, K.Waddell _Cherenkov Detector Pressures_ (2022), EMPHATIC docdb 1184 https://emphatic-docdb.fnal.gov/cgi-bin/sso/ShowDocument?docid=1184
    - code to compute the pressures can be found at: https://github.com/EMPHATICSoft/emphaticsoft/tree/main/GasCherenkov

- Other attached documents obtained via personal communication, available in https://github.com/EMPHATICSoft/wiki/tree/main/GasCherenkov
    - _Cherenkov angles and rings_
    - _Cherenkov mirror alignment procedure_
    - _MTest Downstream Cherenkov PMT Data May 2019_ (mirror alignment data)

This page seems to display rotation counts of the screws controlling the mirror positions https://www-bd.fnal.gov/synoptic/display/MTest/mtest-Cherenkov-tuning

# Gas pressure

## Live monitoring of the pressures values:

https://www-bd.fnal.gov/synoptic/display/MTest/mtest-15

(See the signal names below)

## Accessing history of pressures, and counts:

1. Open ACNET archive page: https://www-bd.fnal.gov/D44/d44_ajax.html
2. In the first column (Name), type the signal name (see below)
3. In the second column (Node), select an event at which the value should be plotted. Full list of event can be found at https://www-bd.fnal.gov/controls/hardware_vogel/tclk.htm E.g., a reasonable choice is end of spill: `FixTr(DUE10) Event e,36,200`
4. Select other options to either plot or retrieve the data. The time in the data series is given in seconds, w.r.t. to the specified start time (T1).

Signal names:
- F:MT5CP2 - upstream detector iFix pressure sensor
- F:MT5CPR - upstream detector pressure sensor
- F:MT6CP2 - downstream detector iFix pressure sensor 
- F:MT6CPR - downstream detector pressure sensor

Note, the two pressure sensors show different values, and the "iFix" ones seem to correspond to the values displayed in the iFix interface used to set the pressures in the Control Room.

- F:TBCCDI - downstream detector inner PMT counts
- F:TBCCDO - downstream detector outer PMT counts (doesn't seem to work as of 2022/2023)
- F:MT6SC1 - scaler 1