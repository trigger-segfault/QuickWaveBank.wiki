This page is a work-in-progress.  And only intended for use by developers.

# File Format

## Header

|Data Type|Value|Description|
|--------:|:----|:----------|
|`char[4]`|"WBND"|File Signature|
|`uint32`|ToolVersion|XACTBld tool version?|
|`uint32`|FormatVersion|Version of *this* file format?|
|[[Segment\|Wave Bank Format#Segment]]\[5\]|Segments|Offset/Length pairs to different data in the wave bank beyond this point|

### Segment

|Data Type|Value|Description|
|--------:|:----|:----------|
|`uint32`|Offset|Absolute offset to data|
|`uint32`|Length|Length of data at offset|

#### Segment Types

The index of each segment determines what type of data is pointed to.

|\#|Name|Details|
|--|:---|:------|
|`0`|[[BankData\|Wave Bank Format#BankData Segment]]|Extended information of this wave bank file (required)|
|`1`|[[EntryMetadata\|Wave Bank Format#EntryMetadata Segment]]|Table of fixed-length structures describing each Wave in the Wave Bank (required)|
|`2`|[[SeekTables\|Wave Bank Format#SeekTables Segment]]|Table of variable-length arrays for each entry with *preprocessed?* offsets used for seeking (optional)|
|`3`|[[EntryNames\|Wave Bank Format#EntryNames Segment]]|Table of fixed-length names for each entry (optional)|
|`4`|[[EntryWaveData\|Wave Bank Format#EntryWaveData Segment]]|Table of raw audio data pointed to by structures in EntryMetadata|

## BankData Segment

|Data Type|Value|Description|
|--------:|:----|:----------|
|`uint32`|Flags|WaveBank flags...|
|`uint32`|EntryCount|Number of Waves|
|`char[64]`|BankName|Name of wave bank|
|`uint32`|EntryMetadataSize|Fixed size of each metadata structure in [[EntryMetadata\|Wave Bank Format#EntryMetadata Segment]]|
|`uint32`|EntryNameSize|Fixed size of each entry name in [[EntryNames\|Wave Bank Format#EntryNames Segment]]|
|`uint32`|Alignment|Alignment of entry audio data in [[EntryWaveData\|Wave Bank Format#EntryWaveData Segment]]|
|`uint32`|CompactFormat|Format for all Waves when Compact flag|
|`uint64`|BuildTime|Build `FILETIME` of the wave bank|


## EntryMetadata Segment

```cs
N = BankData.EntryCount;
compact = (BankData.Flags & Compact);
typeof(Entry) = (compact ? EntryFull : EntryCompact);
sizeof(Entry) = BankData.EntryMetadataSize;
```

|Data Type|Value|Description|
|--------:|:----|:----------|
|*Entry[N]*|Entries|Table of Wave Entry metadata|


### EntryFull

|Data Type|Value|Description|
|--------:|:----|:----------|
|`uint32`|FlagsAndDuration|EntryFlags and duration (in total samples)|
|`uint32`|Format|Individual entry mini wave format|
|`uint32`|PlayOffset|Offset to raw audio data (in bytes) relative to [[EntryWaveData\|Wave Bank Format#EntryWaveData Segment]]|
|`uint32`|PlayLength|Length of raw audio data (in bytes)|
|`uint32`|LoopStart|The start **sample** position for looped audio|
|`uint32`|LoopDuration|The duration **in samples** of the looped audio region|

### EntryCompact

|Data Type|Value|Description|
|--------:|:----|:----------|
|`uint32`|OffsetAndLengthDeviation|Combined PlayOffset/PlayLength of entry audio data|

|Data Bits|Value|Description|
|--------:|:----|:----------|
|`bits[ 0:21]`|CompactOffset|`(value & 0x1fffff)`|
|`bits[21:32]`|LengthDeviation|`(value >> 21) & 0x7ff`|

```cs
UInt32 value = reader.ReadUInt32();
CompactOffset = (value & 0x1fffff);
// Deviation in data length to account for BankData.Alignment
LengthDeviation = (value >> 21) & 0x7ff;

PlayOffset = CompactOffset * BankData.Alignment;

UInt32 nextOff;
if (i+1 < BankData.EntryCount)
  nextOff = Entries[i+1].PlayOffset;
else
  nextOff = Header.Segments[4].Length; //EntryWaveData
PlayLength = (nextOff - PlayOffset) - LengthDeviation;
```

## SeekTables Segment

```cs
N = BankData.EntryCount;
SeekTablesStart = N * 4; //sizeof(UInt32)
```

|Data Type|Value|Description|
|--------:|:----|:----------|
|*uint32[N]*|Offsets|Offset **in bytes** to entry seek table relative to Tables field|
|*EntrySeekTable[&gt;]*|Tables|Entry seek table data pointed to by Offsets|

### EntrySeekTable

Skip the current entry seek table if `Offsets[i] == 0xffffffff`

```cs
Position = Offsets[i] + Header.Segments[2]; /*SeekTables*/ + (BankData.EntryCount * 4); //sizeof(UInt32)
```

|Data Type|Value|Description|
|--------:|:----|:----------|
|`uint32`|Count|Number of values|
|*uint32[Count]*|SeekTable|Entry Wave seek table indices|

## EntryNames Segment

```cs
N = BankData.EntryCount;
Len = BankData.EntryNameSize;
```

|Data Type|Value|Description|
|--------:|:----|:----------|
|*char[N][Len]*|Names|Fixed length name of each Wave entry|


## EntryWaveData Segment

|Data Type|Value|Description|
|--------:|:----|:----------|
|*bytes*|RawData|Raw audio data pointed to by Entry metadatas' PlayOffset and PlayLength|


## See Also

* [DirectXTK/xwbtool.cpp](https://github.com/microsoft/DirectXTK/blob/master/XWBTool/xwbtool.cpp)
* [MonoGame/WaveBank.cs](https://github.com/MonoGame/MonoGame/blob/develop/MonoGame.Framework/Audio/Xact/WaveBank.cs)
* [FNA/WaveBank.cs](https://github.com/FNA-XNA/FNA/blob/05d713395efaa6c2cf7017b7e8a2b9c3c45ff626/src/Audio/WaveBank.cs)
* [FNA-1/WaveBank.cs](https://github.com/markmnl/FNA-1/blob/master/src/Audio/WaveBank.cs)
* [TExtract/XactExtractor.java](https://github.com/antag99/TExtract/blob/master/TExtract/src/com/github/antag99/textract/extract/XactExtractor.java)
* [SharpDX/WaveBankReader.cs](https://github.com/sharpdx/Toolkit/blob/master/Source/Toolkit/SharpDX.Toolkit.Audio/WaveBankReader.cs)