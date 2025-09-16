# DataManual

> This is the *data* manual for the TIM project. There is a separate manual for *code*. 

**Important:** The *entire* data pipeline from raw data (e.g. foto of a book page) all the way through to final output (a regression table in the paper) must be reproducible. Therefore:

1. Never delete any raw data
2. process entire pipeline repeatedly to check it's still working (this is related to *code* as well).

## Google Drive

* All data must be stored on the shared google drive [`TIM`](https://drive.google.com/drive/folders/1PK4znJoFc5thRlw__QWaU5RhiWjSH1gY?usp=sharing)
* You can store temp data on your computer while you are performing a certain task, but all required input data to reproduce each step of the pipeline must be stored on the drive.

### Raw Data

* Raw data should be in `Data/Raw`
* `Data/Raw` should contain only **folders**, not actual data sheets
* subfolders of `Data/Raw` should be named by source. For instance `Data/Raw/Archivio-TIM`. (Currently it's a mess and needs to be cleaned up)
* The **only** exception to the subfolders rule is a sheet called `INDEX` which sits at `Data/Raw` and contains the index sheet of where which raw data file can be found. 
* Unless there is a logically sound reason to compress files into a zip archive, don't do so. Photos, for example, are much easier to handle if they are uncompressed. We will reconsider once we reach a storage space limit.

### Derived/Processed Data

* goes into `Data/Processed`
* Example: A spreadsheet containing all comuni in 1964 and their connection status in 1964 and all previous years goes into `Data/Processed`


## Naming Conventions

* Every folder and filename should convey a *meaning*, where applicable. Thousands of photos of books do not need to be renamed manually, but the folder containing the photos should carry enough information so that the content can be classified. For example, a useful path for one set of photos could be `TIM/Data/Raw/Relazione-ASST/1966/Volume1/Box3` etc. I have no idea whether `1966/Volume1/Box3` makes any sense, but I hope you get the idea.
* Avoid Blanks in folder and file names. `Foto Relazione ASST` is not a good name. Blanks cause issues on different OS. `Foto-Relazione-ASST` is a good name.


## Confidentiality

We are not allowed to share any raw data extracted from the TIM Archive without prior permission. 


## Must Read

1. https://web.stanford.edu/~gentzkow/research/CodeAndData.pdf
1. https://res-reproducibility.github.io/IEA2025/#/title-slide


## Other References

https://stanfordhpds.github.io/lab_manual/





