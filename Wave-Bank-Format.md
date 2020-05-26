This page is a work-in-progress.  And only intended for use by developers.

# File Format

## Header

|Data Type|Name|Details|
|--------:|:---|:------|
|`char[4]`|"WBND"|File Signature|
|`uint32`|ToolVersion|XACTBld tool version?|
|`uint32`|FormatVersion|Version of *this* file format?|
|[[Segment\|Wave Bank Format#Segment]]\[5\]|Segments|Offset/Length pairs to different data in the wave bank beyond this point|

### Segment

|Data Type|Name|Details|
|--------:|:---|:------|
|`uint32`|Offset|Absolute offset to data|
|`uint32`|Length|Length of data at offset|

#### Segment Types

The index of each segment determines what type of data is pointed to.

|\#|Name|Details|
|--------:|:---|:------|
|`0`|[[BankData\|Wave Bank Format#BankData Segment]]|Extended information of this wave bank file (required)|
|`1`|[[EntryMetadata\|Wave Bank Format#EntryMetadata Segment]]|Table of fixed-length structures describing each Wave in the Wave Bank (required)|
|`2`|[[SeekTables\|Wave Bank Format#SeekTables Segment]]|Table of variable-length arrays for each entry with *preprocessed?* offsets used for seeking (optional)|
|`3`|[[EntryNames\|Wave Bank Format#EntryNames Segment]]|Table of fixed-length names for each entry (optional)|
|`4`|[[EntryWaveData\|Wave Bank Format#EntryWaveData Segment]]|Table of raw audio data pointed to by structures in EntryMetadata|

## BankData Segment



## EntryMetadata Segment


## SeekTables Segment


## EntryNames Segment


## EntryWaveData Segment


