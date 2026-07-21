Start by setting up access to the NLDS: https://help.jasmin.ac.uk/docs/short-term-project-storage/nlds-step-by-step/

The NLDS documentation is accessible here: https://cedadev.github.io/nlds-client/

The following example is given using a 10-month integration of the MH suite for the year 2003. Revise paths and filenames accordingly.

<details>
<summary><strong>  1) Create a file containing a list of all the files to transfer </strong></summary>

This is most easily done using the Linux `find` command, e.g.:

```
find /gws/ssde/j25b/nerc_4see/atb299/MH_restart_creation/u-dy252/2003 -type f > list.2003
```

Note that the list must include the absolute path for each file.

If the list of files is too long it can be split into multiple files of e.g. 500 lines:

```
split -l 500 list.2003 list.2003_
```

</details>

***

<details>
<summary><strong>  2) Submit a `putlist` to copy files to the NLDS </strong></summary>

The command to copy the list of files to the NLDS is:

```
nlds putlist -l 4SEE -u atb299 -g nerc_4see -t simulations:4SEE_MH -t experiment:MH2003 -b putl_2003 ./list.2003
```

The arguments used are:

```
  -u, --user TEXT           The username to put files for.
  -g, --group TEXT          The group to put files for.
  -l, --label TEXT          The label of the holding to put files into.  If
                            the holding already exists then the files will be
                            added to it.  If the holding does not exist then
                            it will be created with the label. If this option
                            is omitted then a new holding with a random label
                            will be created.
  -b, --job_label TEXT      An optional label for the PUT job, that can be
                            viewed when using the stat command
  -t, --tag TAG             The tags of a holding to put files into.  If a
                            holding with the tags already exists then the
                            files will the added to that holding.  If the
                            holding does not exist then it will be created
                            with the tags and either a random label or a named
                            label,if the label parameter is also supplied.
                            The set of tags must guarantee uniqueness of the
                            holding.
```

Use of additional tags to allow retrieval of unique sets of files to be found and/or recovered is recommended. I recommend keeping a record of the `nlds putlist` command and the corresponding file list. 


</details>

***

<details>
<summary><strong>  3) Checking the status of a putlist </strong></summary>

To check the status of a `putlist`, use:

```
nlds stat -g nerc_4see -b putl_2003
```

If your default group (specified in the ~/.nlds-config) is not `nerc_4see` then it is necessary to specify it as above. 

Following these instructions, it is likely that all `putlist` commands will return a `state           : COMPLETE_WITH_WARNINGS` along with warnings like:

```
Tag with key:experiment could not be added to holding with label:4SEE as that tag already exists.  Tags can be modified using the meta command
```

These can be safely ignored. If the transaction returns `FAILED` or `COMPLETE_WITH_ERRORS` then some or all of the data was not transferred successfully. 

</details>

***


<details>
<summary><strong>  4) Finding your data </strong></summary>

The location and details of all files can be found using the `find` command:

```
nlds find -g nerc_4see
```

An important column to note is `storage`. This tells you where the files reside: `O` = Object Storage, `O + T` = Object Storage and Tape, `T` = Tape. Files will migrate over time from the Object Storage cache to Tape. Files on Object Storage will be faster to access. 

Additional arguments allow you to search for files belonging to all users of a group (`-g nerc_4see -A`), or belonging to a specific tag (`-t experiment:MH2003`):

```
  -u, --user TEXT                 The username to find files for.
  -g, --group TEXT                The group to find files for.
  -A, --groupall                  Find files that belong to a group, rather
                                  than a single user
  -l, --label TEXT                The label of the holding which the files
                                  belong to.  This can be a regular expression
                                  (regex) if the -x/--regex flag is also used.
  -t, --tag TAG                   The tag(s) of the holding(s) to find files
                                  within.
```

If `nlds stat -b` returns multiple transactions it may be necessary to add another argument (e.g. `-i ####`) to see the details of a unique transaction:

```
nlds stat -g nerc_4see -b putl_2015_run9 -i 7630
```

From here it is possible to identify the `transaction id` for a single transaction and then use something like:

```
nlds find -g nerc_4see -n 9d33402a-f3a7-43eb-9652-a398de11bd0d
```

to see which storage the individual files are stored on. 


</details>

***
