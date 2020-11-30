# TSBToolSupreme Wiki

TSBToolSupreme is a ROM editor for Tecmo Super Bowl.

It will edit:
1. Original TSB (NES)
1. cxrom's 32 team ROM (NES)
1. TSB1 (SNES)
1. TSBII (SNES)
1. TSBIII (SNES)

It works on data that looks like the following:
```
TEAM = bills SimData=0xab0
QB1, qb BILLS, Face=0x52, #0, 25, 69, 13, 13, 56, 81, 81, 81 ,[3, 12, 3 ]
QB2, frank REICH, Face=0x22, #14, 25, 69, 13, 13, 31, 44, 25, 50 ,[3, 3, 2 ]
RB1, thurman THOMAS, Face=0x83, #34, 38, 69, 63, 25, 75, 50 ,[10, 7, 8, 8 ]
RB2, jamie MUELLER, Face=0x51, #41, 44, 69, 25, 88, 50, 25 ,[5, 3, 6, 2 ]
...
```

The goal in using a plain text, comma separated format is to allow other programs, spreadsheets, webpages, ect... to generate content or work with it easily (especially Excel via 'csv' format). 

