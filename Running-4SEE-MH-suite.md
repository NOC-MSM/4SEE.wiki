<summary>Login to ARCHER2\/PUMA2</summary>

### You can add a header

You can add text within a collapsed section.

You can add an image or a code block, too.

```ruby
   puts "Hello World"
```

</details>

Firstly, log in to ARCHER2 and then PUMA2. Reminder: 

```
ssh –AY {username}@login.archer2.ac.uk 
```
 

where you’ll be asked for your TOTP code from an authenticator app. Then  

```
ssh –Y puma2 
```

You will be asked to provide your MOSRS password so that you can use Rose and run suites. 

 

Copy suite 

(can just do rosie copy u-dx896 for this step, making sure to use all lower case for the owner=... in the commit message) 

Then, launch Rose: 

rosie go & 

 

There is a search bar on the GUI beside a house symbol:  

 

In it, type u-dx896 and press Enter. Right click on the suite and select “Copy suite”. Note that the search results will show up multiple suites (including copies of this suite), so make sure it’s definitely u-dx896. 

Now you should have a local version of the suite under a new suite-id.  

** Change the archer2 id in ‘user account for HPC tasks’ in Suite conf >Project Accounting** 

 

Change run year and restarts 

Before running it, you’ll need to change the run year and restart files. 

Firstly to change the run year, lets do this with the Rose GUI. Either double click your new suite or right click and select “Edit Suite”.  

Then from the left-hand column, click the arrow beside “suite conf” and navigate to “Run Initialisation and Cycling”. Here you can change the year from the default 1993 to another year between 1994 and 2015 – see below for list of years that are being/have been run. 

Next, the restart files need to be changed to reflect this new start year. This can be done in the Rose GUI or via the command line. 

 

Via Rose GUI 

For the Rose GUI method, first click “nemo and cice” from the left column. An arrow now appears, click this to get an expanded list of options. “Restart files” should be the first option that appears, so click this. You will see the paths of the ocean, iceberg and CICE restart files but pointing to the ones for 1993. Update the year for all 3 files to whatever year you’re running. 

For the atmosphere restart, click “um” and again the arrow that appears beside it to expand the options. Then expand “namelist” and again “Reconfiguration and Ancillary Control” (see below screenshot). Within “General technical options”, you’ll see a variable called ainitial. This points to the atmosphere restart, so again update the year from 1993 to the relevant year. 

 

 

Via command line 

To do this from the command line, first navigate to the path of your new suite on PUMA2. This should be ~/roses/u-{suite_id}/ 

Then in that directory, run: 

grep -rni "1993.*01.*01" * 

 

This will locate the 4 restarts (ocean, iceberg, sea ice, atmosphere) e.g.: 

 

Open the two rose-app.conf files that appear and update the years of all 4 restarts. 

 

Running the suite 

The suite is now ready to run. 

To do this, Cylc8 needs to be enabled: 

 

export CYLC_VERSION=8 

 

This line can be added to your .bashrc file so that it automatically gets set when you log in. 

Once Cylc8 is enabled, run the command (from PUMA2): 

cylc vip u-{suite_id} 

The suite should now start running. You can confirm this using the Cylc8 terminal user interface: 

cylc tui u-{suite_id} 

 

And continue monitoring the status of your run using the TUI. 

 

Manually release after 1 month 

The suite will automatically pause after one month. You will need to manually trigger it to run again using this command (on PUMA2): 

cylc release u-{suite_id}/run1 --all 

 

This is assuming this is the first time you ran that suite (i.e. run1). If it’s been run before, then check which run number it is (the cylc tui tells you this) and put the relevant number. 

 

Model output 

The output of the runs can be found on ARCHER2 in a path like this:  

/work/n02/n02/{your_username}/cylc-run/u-{suite_id}/run1/share/cycle/ 

 

NOTE: The suite originally “pruned” output every 6 months - basically deleting the oldest output so that only the most recent 6 months of data is stored, and pruning restart files up to 3 months. To avoid data loss I have increased both of these to 12 months. But if for some reason you’re running more than 12 months (shouldn’t be needed for 4SEE), make sure to have the data moved off ARCHER2 or it will be lost! 

Conversely, if you are running out of space on your work directory on ARCHER2, you may need to manually move and delete files more frequently than every 12 months. We can adjust these settings once automatic archiving has been set up. If needed though, these settings can be changed in “Housekeeping” in the Rose GUI. 

You can check your work directory usage on SAFE – but this is only updated twice a day, or if you go to /work/n02/n02/{your_username}, and type 

lfs quota -hu {your_username} . 

It will tell you how much space you’re using and your limit. 

 

 

List of years  

This will allow us to keep track of which years have already been run to avoid duplication. Please tick off the year as soon as you begin a run – not just when it’s completed. 

Year (tick box to mark as running/complete) 

 

Who ran it 

1993 

Amber 

1994 

Amber 

1995 

Amber 

1996 

Amber 

1997 

Amber 

1998 

Jeremy 

1999 

Jeremy 

2000 

Amber 

2001 

 

2002 

 

2003 

 

2004 

 

2005 

 

2006 

 

2007 

 

2008 

 

2009 

 

2010 

 

2011 

 

2012 

 

2013 

 

2014 

 

2015 

Bablu 

 