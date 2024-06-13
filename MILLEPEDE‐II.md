**IN PROGRESS; CONTACT THOMAS BARBERA (trbarbera221@gmail.com) WITH ANY QUESTIONS/CONCERNS/INFORMATION**

MILLEPEDE-II is the intended software for multi-detector alignment for the EMPHATIC collaboration.

The following pages provide information on installing and using Millepede for track alignment:

[Millepede Main Page](https://www.desy.de/~kleinwrt/MP2/doc/html/index.html)

[Millepede Draft Manual](https://www.desy.de/~kleinwrt/MP2/doc/html/draftman_page.html)

[Millepede Tutorial](https://www.desy.de/~kleinwrt/MP2/doc/html/test_brlf_page.html)


---------

To install Millepede on a Linux system:

---------
Step 1
---------

Run the following command in the directory where you want Millepede to be contained:

```git clone --depth 1 --branch V04-16-03 \ https://gitlab.desy.de/claus.kleinwort/millepede-ii.git target```

This will create a directory called "target" that contains the Millepede code.

---------
Step 2
---------

Navigate to the `target` directory, and call the command:

```make pede```

This will create all necessary files to run Millepede-II within the target directory.

---------
Step 3 (Optional)
---------
To test the installation of Millepede, run the simple test case:

```./pede -t```

This creates and uses the necessary text and binary files to execute Millepede.

---------

**User Manual for Millepede**

Millepede II is separated into two programs, **Mille** and **Pede**.Mille is designed to be called in user programs to write binary data files to be read into Pede. Pede then requires these binary files, alongside text files for steering information, and produces text files containing the results of the track alignment.

---------
Mille
---------

Mille requires several inputs from the user, summarized below:

```
n_(lc) : The number of local parameters

n_(gl) : The number of global parameters

z : Residuals of all measurements (= y_i - f(x,**q**,**p**) 

Array of df/dq_j (influence of each local parameter)

Array of df/dp_l (influence of each global parameter)

σ : Standard deviation of each measurement
```
Information on how to calculate each variable is found within the Millepede Draft Manual.

---------
Pede
---------



