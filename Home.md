# Welcome to TTS Demo Wiki page!

## Helpful links:

[Tutorial by joeholley](https://youtu.be/aMRqPGD0_To)

[Sheets API Go Quickstart](https://developers.google.com/sheets/api/quickstart/go)

[Getting Started with GO](https://go.dev/doc/tutorial/getting-started)

[Google TTS API Voices](https://cloud.google.com/text-to-speech/docs/voices)

[Speech Synthesis Markup Language (SSML)](https://cloud.google.com/text-to-speech/docs/ssml)

Argument Usage:
* --crange (string) : sheets column to write checksums, for detecting changes to input (default "L2")
* --dryrun : Make no tts API calls, record no checksums, and output no files (default true)
* --filenamecolumn (string): column used to label mp3 files. (default "A2")
* --folder(string) : specify the folder name for the audio files to be created in drive
* --ignorechecksums : Make tts API calls even if it appears we have done it before based on checksums
* --lang (string) : language code for text to speech (default "en-US")
* --range (string) : sheets column to read for input to convert to speech (starting cell) (default "C2")
* --sheetid (string) : Google Sheets Document ID. Found in URL (default "1iKGLxmU83DBY_v6GBJHWssjLh_Mzqm9djFsYGNDc1IM")
* --sheetname (string) : Which sheet in the spreadsheet (specified by ID) to read (default "Introduction")
* --voicename (string) : Name of the voice used (default "en-US-Wavenet-H")* 


Other:

`Example Query to get cells from other sheets:
=query({Introduction!A2:C;BundleInspection!A2:C;PackageInspection!A2:C;RollsInspection!A2:C},"Select * where Col1 is not null ")
`

`Translate cell:
=GOOGLETRANSLATE(B2,"en","es")
`