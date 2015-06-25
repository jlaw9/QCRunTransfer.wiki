Understanding The QC Scripts Output
===================================

So you pushed a run to the analysis server, the QC scripts ran, and you got an email with a spreadsheet. Now what? 
Was there an error? Did you not get a spreadsheet? Did something fail QC that was supposed to pass? 

Here are the different possible scenarios I could think of.
- [Everything passes QC](). Runs are compared and merged no problem.
- [Multiple runs fail the 3x3 table error rate cutoff]()
   - [Which run is the culprit?]()
   - [Tumor LOH?]() (Loss of Heterozygosity)
- How to [select which runs pass the QC process and merge them]()
- How to [correct a mistake]() made by the QC scripts
- [Troubleshooting a "status" of "failed"]()

### Everything passes QC

[xlsx](https://raw.githubusercontent.com/wiki/jlaw9/QCRunTransfer/media/pair_253_QC.xlsx)

### Multiple runs fail the 3x3 table error rate cutoff

#### Finding the culprit run

#### What does an LOH event look like in a tumor sample?

A tumor sample could have a large LOH (Loss Of Heterozygosity) event.

### Select which runs pass the QC process and merge them

### Correct a mistake 

### Troubleshooting a "status" of "failed"