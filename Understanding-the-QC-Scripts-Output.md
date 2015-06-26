Understanding the QC Scripts Output
=======================================================

So you pushed a run to the analysis server, the QC scripts ran, and you got an email with a spreadsheet. Now what? 
Did something fail QC that was supposed to pass? 

- For an overview of the QC pipeline, see [Through the Pipeline](https://github.com/jlaw9/TRI_Scripts/wiki/Automated-Pipeline#through-the-pipeline). 
- For a more in-depth description of every run metric, see the protocol [1.3 QC Run](https://github.com/jlaw9/TRI_Scripts/wiki/1.3-QC-Run). 
- For a more in-depth description of the 3x3 tables, see the protocol [1.4 Compare Runs](https://github.com/jlaw9/TRI_Scripts/wiki/1.4-Compare-Runs).

Here are the different possible scenarios of results or output from the QC scripts.
- [Final Pass QC]() - "sample_status": "merged_pass"
- [Not Enough Coverage]() - "sample_status": "pushed", "pending_merge", or "awaiting_more_sequencing"
- [Run Fails QC]() - "sample_status": "pushed" or "pending_merge"
- [Multiple runs fail the 3x3 table error rate cutoff]() - "sample_status": "pending_3x3_review"
   - [Finding the Culprit Runs]()
   - [Tumor LOH?]() (Loss of Heterozygosity)
- [Select which runs pass/fail the QC process and merge them]()


### Email

When the QC scripts finish, you should get an email from the server like this example:

![](https://raw.githubusercontent.com/wiki/jlaw9/QCRunTransfer/media/example_email.png)

If you did not receive an email, either your email was typed in wrong in the QCRunTransfer plugin settings, or your analysis server is not [set up to send emails](https://github.com/jlaw9/TRI_Dev/wiki/Setting-up-the-Server#automated-emails)

### Final Pass QC

Our goal is to get enough coverage to have quality data across all the samples in a cohort.
- For tumor/normal samples, our goal is to have > 90% targeted bases covered at 30x in the tumor/normal 3x3 table comparison.
- For germline only projects, our goal is to have > 90% targeted bases covered at 30x in the germline bam file.  

Here is an example of a tumor/normal sample where multiple normal runs fail the individual QC cutoffs, and multiple tumor runs were merged to get > 90% targeted bases covered at 30x in the tumor/normal comparison.
[pair_253_QC.xlsx](https://raw.githubusercontent.com/wiki/jlaw9/QCRunTransfer/media/pair_253_QC.xlsx)

### Run Fails QC

You should be able to see what the cutoffs were used for this sample in the last two columns of the spreadsheet. If a run is a borderline fail and should be labelled as a pass, see [select which runs pass/fail the QC process and merge them](). If the sample does not pass the > 90% targeted bases covered at 30x cutoff, the sample will have to be resequenced.

### Multiple runs fail the 3x3 table error rate cutoff

There are multiple reasons two runs from the same sample can fail the 3x3 table error rate cutoff.
- Too many sequencing errors were introduced by the proton or PGM due to unfavorable conditions (heat, humidity) or hardware/software malfunctions.
- Something went wrong with the library preparation step
- The sequencing run or sample could've been labelled incorrectly otherwise known as a sample swap.
- A Tumor sample from a tumor/normal comparison could have LOH (Loss of Heterozygosity). 

##### Finding the culprit run(s)

How do you know which run is causing the high error rate?

Unless you have more than two runs, there is almost no way to know. With more than two runs, you should be able to tell which run(s) is(are) consistently part of failing 3x3 tables. For example: consider the runs N-1, N-2 and N-3. N-1vsN-2 fail. N-1vsN-3 pass. N-2vsN-3 fail. By these three runs, you can tell that N-1 and N-3 pass when compared to each other and N-2 fails when it's compared to the other runs. Therefore, N-2 is the failing run, and N-1 and N-3 pass.

Once you have figured out which runs are passing, [select which runs pass/fail the QC process and merge them]().

##### What does an LOH event look like in a tumor sample?

A tumor sample could have a large LOH (Loss Of Heterozygosity) event. LOH is most likely the result of a large deletion of a chromosome. High levels of stroma (normal cells) mixed in with your tumor cells can also lead to LOH-like results. You can usually judge if your tumor sample has an LOH event using the following techniques:
- Allele frequency histogram.
    Example of Normal allele frequency histogram:
    ![](https://raw.githubusercontent.com/wiki/jlaw9/QCRunTransfer/media/B_033_N-1_histogram_JL_03302015.png)
    Examples of LOH candidate histograms:
    ![](https://raw.githubusercontent.com/wiki/jlaw9/QCRunTransfer/media/B_033_T-1_histogram_JL_03302015.png)
    ![](https://raw.githubusercontent.com/wiki/jlaw9/QCRunTransfer/media/B_055_T-1_histogram_JL_03272015.png)
- HET->WT and HET->HOM high cell counts. These cells will have elevated numbers of changes because if the Tumor has a large deletion, it is left with only one allele at a location where it was heterozygous for two alleles. The tumor will show up as either homozygous reference (WT) or homozygous mutant (HOM) while the normal will stay heterozygous for both alleles (HET). Therefore the increase in HET->WT and HET->HOM cell counts.
    ![](https://raw.githubusercontent.com/wiki/jlaw9/QCRunTransfer/media/example_LOH_3x3s.png)
- HET/HOM ratio skewed due to low number of HET variants. Normally we would expect the HET/HOM ratio to be around 1.5, but if many HET variants are counted as HOM, we would expect the ratio to decrease (-HET/+HOM).
    ![](https://raw.githubusercontent.com/wiki/jlaw9/QCRunTransfer/media/example_LOH_het_hom.png)

When we develop a CNV (Copy Number Variation) pipeline for PNET and other datasets, LOH events will become much clearer.

### Select which runs pass/fail the QC process and merge them

`QC_sample.py` will merge only the runs that pass both the individual run cutoffs and the 3x3 table error rate cutoff. 

To change the pass/fail status of a run, locate the run's JSON file (see [Sample and Run Organization](https://github.com/jlaw9/TRI_Scripts/wiki/1.1-Organize-Sequencing-Files#sample-and-run-organization) for help on locating your sample or run), open it using a text editor such as vim or nano, and set the "pass_fail_status" and/or "pass_fail_3x3_status" to either "pass" or "FAIL". Next open the sample JSON file, and set "sample_status" = "pending_merge", and "status" = "pending". Finally, either run [`tri_driver.py`](https://github.com/jlaw9/TRI_Scripts/wiki/Automated-Pipeline#scripts-overview), or wait for the [cron](https://github.com/jlaw9/TRI_Dev/wiki/Setting-up-the-Server#cron-jobs) job to find and run this sample. 