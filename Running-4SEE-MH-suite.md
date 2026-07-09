<details>
<summary><strong> Login to ARCHER2/PUMA2 </strong></summary>

Firstly, log in to ARCHER2 and then PUMA2. Reminder: 

```
ssh –AY {username}@login.archer2.ac.uk 
```
 
where you’ll be asked for your TOTP code from an authenticator app. Then:  

```
ssh –Y puma2 
```

You will be asked to provide your MOSRS password to commit changes to rose suites. 

</details>

***



<details>
<summary><strong> Copy suite </strong></summary>

This can be done either from the command line (1) or from rose (2):

 **1) Command line:**

To copy the suite for creating November restarts:

```
rosie copy u-dx896 
```

or to copy the suite set up **for running the ensembles**:

```
rosie copy u-dy890 
```

Make sure to use all lower case for the owner=... in the commit message. Then edit `rose-suite.conf`, find and update the following line: 

```
ARCHER2_USERNAME='your_archer2_username'
```




 **2) Using the Rose GUI:**

```
rosie go & 
```
 

There is a search bar on the GUI beside a house symbol:  
[[https://github.com/NOC-MSM/4SEE/blob/main/images/wiki/MH_howto1.png]]

In it, type u-dx896 and press Enter. Right click on the suite and select “Copy suite”. Note that the search results will show up multiple suites (including copies of this suite), so make sure it’s definitely u-dx896. For ensemble simulations select the suite u-dy890.

Now you should have a local version of the suite under a new suite-id.  

**Change the archer2 id in ‘user account for HPC tasks’ in Suite conf >Project Accounting** 

</details>

***


<details>
<summary><strong> Change run year and restarts </strong></summary>

Before running it, you’ll need to change the run year and restart files. This can also be done via the GUI or on the command line:

 **1) Via Rose GUI:**

Firstly to change the run year, lets do this with the Rose GUI. Either double click your new suite or right click and select “Edit Suite”.  

Then from the left-hand column, click the arrow beside “suite conf” and navigate to “Run Initialisation and Cycling”. Here you can change the year from the default 1993 to another year between 1994 and 2016 – [see this spreadsheet to see which years and ensemble members still need to be run](https://nocacuk-my.sharepoint.com/:x:/g/personal/atb299_noc_ac_uk/IQBjkvDJh31FTph9pu1vcft1AQk048yDeAnjQdihf9ssZhk?e=1l6dMZ&wdExp=TEAMS-TREATMENT&web=1&isSPOFile=1&ovuser=b8fab1d4-ed23-4180-9900-2d2a7880e9ba%2Cambwal%40noc.ac.uk&clickparams=eyJBcHBOYW1lIjoiVGVhbXMtRGVza3RvcCIsIkFwcFZlcnNpb24iOiI1MC8yNjA0MDQwMTcxMCIsIkhhc0ZlZGVyYXRlZFVzZXIiOmZhbHNlfQ%3D%3D&linkOpenTime=1780912871021). 

Next, the restart files need to be changed to reflect this new start year. This can be done in the Rose GUI or via the command line. 

For the Rose GUI method, first click “nemo and cice” from the left column. An arrow now appears, click this to get an expanded list of options. “Restart files” should be the first option that appears, so click this. You will see the paths of the ocean, iceberg and CICE restart files but pointing to the ones for 1993. Update the year for all 3 files to whatever year you’re running. 

For the atmosphere restart, click “um” and again the arrow that appears beside it to expand the options. Then expand “namelist” and again “Reconfiguration and Ancillary Control” (see below screenshot). Within “General technical options”, you’ll see a variable called ainitial. This points to the atmosphere restart, so again update the year from 1993 to the relevant year. 

[[https://github.com/NOC-MSM/4SEE/blob/main/images/wiki/MH_howto2.png]]

 **2) Via command line:**

To do this from the command line, first navigate to the path of your new suite on PUMA2. This should be ~/roses/u-{suite_id}/ 

Edit `rose-suite.conf` and change the year in this line:

```
BASIS=1993,1,1,0,0,0
```

Then in that directory, run: 

```
grep -rni "1993.*01.*01" * 
```

This will locate the 4 restarts (ocean, iceberg, sea ice, atmosphere) e.g.: 

[[https://github.com/NOC-MSM/4SEE/blob/main/images/wiki/MH_howto3.png]]

> **Note:**
> For ensembles starting on November 1st change the month in the regular expression to 11:
>
> ```
> grep -rni "1993.*11.*01" * 
> ```

Open the two rose-app.conf files that appear and update the years of all 4 restarts. 

The suite is now ready to run. 

</details>

***

 
<details>
<summary><strong> Running the suite </strong></summary>
 
To do this, Cylc8 needs to be enabled: 

```
export CYLC_VERSION=8 
```

This line can be added to your .bashrc file so that it automatically gets set when you log in. 

<br />

> **Note:**
> For ensemble members it is also necessary to edit `rose-suite.conf` and change the `ENS_MEMBER` as appropriate.

<br />

Once Cylc8 is enabled, run the command (from PUMA2): 

```
cylc vip u-{suite_id} 
```

The suite should now start running. You can confirm this using the Cylc8 terminal user interface: 

```
cylc tui u-{suite_id} 
```
 
And continue monitoring the status of your run using the TUI. 

<br />

**Manually release after 1 month**

> **Note:**
> For suites set up to run ensemble members the automatic pause has been removed. Suites should run the full 4-month integration without any further intervention.

The suite will automatically pause after one month. You will need to manually trigger it to run again using this command (on PUMA2): 

```
cylc release u-{suite_id}/run1 --all 
```

This is assuming this is the first time you ran that suite (i.e. run1). If it’s been run before, then check which run number it is (the cylc tui tells you this) and put the relevant number. 

Additional ensemble members may be run simultaneously by editing the `ENS_MEMBER=N` in the `rose-suite.conf`, incrementing `N` and resubmitting: 

```
cylc vip u-{suite_id} 
```

Cylc will launch a new run and inform you that, e.g.:

```
NOTE: 2 runs of "u-dz877" are already active:
  ▶ u-dz877/run1 puma2.archer2.ac.uk:43142 4100069
  ▶ u-dz877/run2 puma2.archer2.ac.uk:43017 4127528
```

To monitor your running instances you will need to specify which run when submitting `cylc tui`, e.g.: `cylc tui u-dy252/run1`.


A lighter touch way to monitor all the jobs is to define an alias in your .bashrc on Archer2 (not Puma):

```
alias qss='squeue -u <username> -o "%.18i %.9P %.8j %.8u %.20S %.2t %.10M %.6D %R"'
```


### If a job fails during a run

**Re-trigger job**

Sometimes a particular job that is part of the Cylc workflow will fail, and you will not want to restart the entire suite to fix it. You can easily _retrigger_ the job using the Cylc tui.
For example, below the job **coupled** has failed (indicated by the red box).

<img src="https://github.com/NOC-MSM/4SEE/blob/main/images/wiki/MH_howto4.png" width="400">

Navigate using arrows to the failed job and press enter. The following box will appear with a list of options. Using the down arrow, navigate to the very bottom of the list to **trigger** and press enter.

<img src="https://github.com/NOC-MSM/4SEE/blob/main/images/wiki/MH_howto5.png" width="400">

This will resubmit that specific job to the queue and it will hopefully run normally. Note that you should check *why* the job failed first by checking the job.err file in case the error needs to be acted on. This method is particularly useful if the job failed because it ran out of time or there was a node failure for example.

> **Note:**
> The fcm_make2_um step occasionally fails with this error in the `job.err`: 
>   [FAIL] /work/n02/n02/ablaker/cylc-run/u-dz877/run19/share/fcm_make_um/fcm-make2.lock: lock exists at the destination
> That folder can be removed (`rm -fr ...`) and the step triggered again.

**If job needs to be edited to solve problem**

In some cases, simply re-triggering won't be enough. You may need to make changes to the job and then update the Cylc workflow to pick up and run with these changes. This can all be done _without_ rerunning the suite.

Firstly, make the necessary changes to the suite using the Rose GUI or command line. Then, launch the Cylc TUI for the specific suite and run.

In the TUI, directly under your username is the suite name and run number e.g. u-dy890/run5. Use the down arrow to navigate to this and press enter. From the options that appear, select "reinstall-reload". This copies the changes from your roses/ directory to the cylc-run/ directory, then updates the running suite with these changes. You can now re-trigger the failed task as above.


</details>

***
 
<details>
<summary><strong> Model output </strong></summary>

The output of the runs can be found on ARCHER2 in a path like this:  

```
/work/n02/n02/{your_username}/cylc-run/u-{suite_id}/run1/share/cycle/ 
```

The output is written to the NVME scratch disk, which is not limited by your /work quota. However, the scratch disk has been known to fill up and cause job failures so proactively moving output to JASMIN and archiving to NLDS is recommended.

> **Note:**
> The suite originally “pruned” output every 6 months - deleting the oldest output so that only the most recent 6 months of data is stored, and pruning restart files up to 3 months. To avoid data loss both of these have been increased to 12 months. If for some reason you’re running more than 12 months (shouldn’t be needed for 4SEE), make sure to have the data moved off ARCHER2 or it will be lost! 

Conversely, if you are running out of space on your work directory on ARCHER2, you may need to manually move and delete files more frequently than every 12 months. We can adjust these settings once automatic archiving has been set up. If needed though, these settings can be changed in “Housekeeping” in the Rose GUI. 

You can check your work directory usage on SAFE – but this is only updated twice a day, or if you go to /work/n02/n02/{your_username}, and type 

```
lfs quota -hu {your_username} . 
```

It will tell you how much space you’re using and your limit. 

</details>

***


 
<details>
<summary><strong> Globus data transfer to JASMIN </strong></summary>

I recommend setting up the command line interface for Globus by following [this JASMIN page](https://help.jasmin.ac.uk/docs/data-transfer/globus-command-line-interface/#initial-setup). This can be done on your laptop - data will not be transferred via the system the CLI is set up on.

On JASMIN, set up a folder on scratch to receive your data: 

```
mkdir -p /work/scratch-pw5/<jasmin-username>/nerc_4see
```

Once a simulation has completed data can be transferred to the [JASMIN XFC](https://help.jasmin.ac.uk/docs/short-term-project-storage/xfc/) using the Globus CLI. First, initialise your xfc directory (`xfc init`) and use `xfc path` to find your xfc path. Then:

```
globus transfer $a2c:/work/n02/n02/<archer2-username>/cylc-run/<suite-id>/runN/share/cycle/ $jdc:<xfc path>/YYYY/runN
```
> **Note:**
> Approximately once per month you will be asked to authenticate your connections to both Archer2 and JASMIN. The command above will tell you if this is the case and you can simply follow the instructions when they appear. For example:
> 
> The resource you are trying to access requires you to re-authenticate.
> message: Session reauthentication required (Globus Transfer)
> 
> Please run:
> 
>     globus session update safe.archer2.ac.uk
> 
> to re-authenticate with the required identities.

This will transfer the output of the simulation to JASMIN scratch space. 

> **Important:**
>  Both the Archer2 scratch space that the data are written to and the JASMIN scratch space the data are transferred to are temporary storage.
> 
> <strong> Files will be automatically deleted after 28 days! </strong>

Once files have been successfully transferred, promptly write the files into the [NLDS](https://github.com/NOC-MSM/4SEE/wiki/Transferring-data-to-JASMIN-NLDS) to avoid data loss. 

Finally, move the daily ocean and atmosphere files to the nerc_4see GWS:

```
mkdir -p /gws/ssde/j25b/nerc_4see/<jasmin-username>/MH_ensemble/YYYY/runN

find . -name "*[oa]_*_day_*" -exec cp {} /gws/ssde/j25b/nerc_4see/<jasmin-username>/MH_ensemble/YYYY/runN \;
```

</details>

***

<details>
<summary><strong> Quick reference </strong></summary>
Once the workflow is set up:

<strong> 1) On PUMA </strong>
```
cd /home/n02/n02/ablaker/roses/<suite-id>
vi rose-suite.conf
```
Edit `ENS_MEMBER=NN` as required, then submit the job:

```
cylc vip <suite-id>
```

Monitor active runs using:

```
cylc tui <suite-id>/runNN
```

`<trigger>` any failed steps (happens occasionally, worth checking ~30 mins after initial submission).


<strong> 2) On system set up with Globus CLI </strong>

```
globus transfer $a2c:/work/n02/n02/<archer-username>/cylc-run/<suite-id>/runNN/share/cycle/ $jdc:/work/scratch-pw5/<jasmin-username>/nerc_4see/YYYY/runNN
```

<strong> 3) On JASMIN </strong>

Transfer (copy) daily files to nerc_4see GWS. This can be done with `/gws/ssde/j25b/nerc_4see/atb299/MH_ensemble/transfer_daily.sh` (take a copy and edit as appropriate).

Archive to NLDS. This can be done with `/gws/ssde/j25b/nerc_4see/atb299/MH_ensemble/NLDS/list_put.sh` (take a copy and edit as appropriate).


<strong> 4) On Archer2 </strong>

Remove data from completed simulations. A single run is ~284 GB, so roughly 1 TB for 4, but each job also contains other data such as uncombined restart files for use during runtime, so they are typically closer to 400 GB. Monitor usage of `scratch (a2fs-nvme)` in Archer2-SAFE. If this fills up jobs will fail.

Completed suites, or suites that are no longer required, can be removed using `cylc clean`. This command accepts wildcards, so for example `cylc clean <suite-id>/run?` will remove run[0..9], whilst `cylc clean <suite-id>` will attempt to remove all runs of that suite. It will prompt for confirmation before proceeding.


</details>

***
