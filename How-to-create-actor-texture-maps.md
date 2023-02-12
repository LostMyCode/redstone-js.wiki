```
Leave a comment and let us know if you have a better way
```

## Step1: Find hardcoded list of texture filename in RedStone.exe using binary editor

![image](https://user-images.githubusercontent.com/63048878/218297489-38d4b971-63ed-433b-a70e-21a74dac07b5.png)

Here is a extracted list of NPC texture filenames from RedStone.exe

```
_C@_09JOAG@ANGEL?4sad
?$AA@.??_C@_0BK@LHDN@PITCHMAN_GRAND_MOTHER?4sad
?$AA@.??_C@_0BK@MGJI@PITCHMAN_GRAND_FATHER?4sad
?$AA@.??_C@_0P@GKLF@PITCHMAN_F?4sad
?$AA@.??_C@_0P@ILPA@PITCHMAN_M?4sad
?$AA@.??_C@_0N@OHMB@GROCER_F?4sad
?$AA@.??_C@_0N@GIE@GROCER_M?4sad
?$AA@.??_C@_0BG@GKPM@SHOPKEEPER_WEAPON?4sad
?$AA@.??_C@_0P@MJNB@MAGICIAN_F?4sad
?$AA@.??_C@_0P@CIJE@MAGICIAN_M?4sad
?$AA@.??_C@_0L@NJNI@WIZARD?4sad
?$AA@.??_C@_0L@HDCM@CADET2?4sad
?$AA@.??_C@_0L@JDED@CADET1?4sad
?$AA@.??_C@_0BB@BJML@INSTRUCTOR_F?4sad
?$AA@.??_C@_0BB@PIIO@INSTRUCTOR_M?4sad
?$AA@.??_C@_0BB@EABO@DANCING_GIRL?4sad
?$AA@.??_C@_0L@LLOK@BAGGER?4sad
?$AA@.??_C@_0BI@ILFK@MERCENARY_SOLDIER_F?4sad
?$AA@.??_C@_0BI@GKBP@MERCENARY_SOLDIER_M?4sad
?$AA@.??_C@_07HEAD@NUN?4sad
?$AA@.??_C@_0L@HBLF@PRIEST?4sad
?$AA@.??_C@_0L@HALG@BISHOP?4sad
?$AA@.??_C@_0BE@DOKD@TEMPLE_KNIGHT_F?4sad
?$AA@.??_C@_0BE@NPOG@TEMPLE_KNIGHT_M?4sad
?$AA@.??_C@_0BA@GNFP@HALBERD_MAN?4sad
?$AA@.??_C@_0L@DOIM@SAILER?4sad
?$AA@.??_C@_09OEDG@MINER?4sad
?$AA@.??_C@_0BA@DACN@WOODCUTTER2?4sad
?$AA@.??_C@_0BA@NAEC@WOODCUTTER1?4sad
?$AA@.??_C@_0M@KGLI@FARMER2?4sad
?$AA@.??_C@_0M@EGNH@FARMER1?4sad
?$AA@.??_C@_0BA@BHN@GYPSY_GIRL2?4sad
?$AA@.??_C@_0BA@OBBC@GYPSY_GIRL1?4sad
?$AA@.??_C@_0P@NAHB@GYPSY_BOY2?4sad
?$AA@.??_C@_0P@DABO@GYPSY_BOY1?4sad
?$AA@.??_C@_0BB@EDNO@GYPSY_WOMAN2?4sad
?$AA@.??_C@_0BB@KDLB@GYPSY_WOMAN1?4sad
?$AA@.??_C@_0P@EIHO@GYPSY_MAN2?4sad
?$AA@.??_C@_0P@KIBB@GYPSY_MAN1?4sad
?$AA@.??_C@_0P@CA@NOBLE_GIRL?4sad
?$AA@.??_C@_0O@IJPL@NOBLE_BOY?4sad
?$AA@.??_C@_0BB@KBJP@NOBLE_WOMAN2?4sad
?$AA@.??_C@_0BB@EBPA@NOBLE_WOMAN1?4sad
?$AA@.??_C@_0P@MKHJ@NOBLE_MAN2?4sad
?$AA@.??_C@_0P@CKBG@NOBLE_MAN1?4sad
?$AA@.??_C@_09GABJ@GIRL2?4sad
?$AA@.??_C@_09IAHG@GIRL1?4sad
?$AA@.??_C@_08LEPL@BOY2?4sad
?$AA@.??_C@_08FEJE@BOY1?4sad
?$AA@.??_C@_0BB@EIK@GRAND_MOTHER?4sad
?$AA@.??_C@_0BB@HFCP@GRAND_FATHER?4sad
?$AA@.??_C@_09OCPB@LADY2?4sad
?$AA@.??_C@_09CJO@LADY1?4sad
?$AA@.??_C@_0P@LLHP@YOUNG_MAN2?4sad
?$AA@.??_C@_0P@FLBA@YOUNG_MAN1?4sad
?$AA@.??_C@_0L@EALP@WOMAN2?4sad
?$AA@.??_C@_0L@KANA@WOMAN1?4sad
?$AA@.??_C@_08CMPE@MAN2?4sad
?$AA@.??_C@_08MMJL@MAN1?4sad
```

## Step2: Refine the data obtained