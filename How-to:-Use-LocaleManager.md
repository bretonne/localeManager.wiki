The Detailed How to Steps can be found in http://nextdoorcoder.blogspot.com/2009/03/how-to-use-localemanager.html.

Or you can just follow the following:

1. . Start the program. Then select base locale directory, e.g. en_us.
![Main window](https://github.com/bretonne/localeManager/blob/master/wiki/localeMain.png)

![Select base locale](https://github.com/bretonne/localeManager/blob/master/wiki/localeSelectBase.png)

2. After clicking ok, the base locale name will be shown in red color on the dialog. Also the sibling sub-directories will be displayed in the list box on the left as existing locale. 

![Target locale](https://github.com/bretonne/localeManager/blob/master/wiki/localeTarget.png)

![selected](https://github.com/bretonne/localeManager/blob/master/wiki/localeSelected.png)

3. After selecting locales to work on, click Load and the worksheet will show as follows. My test input files only have 3 lines so it doesn't look impressive. This window is resizable. This worksheet form shows the resource name, its value in base locale and values in selected locales. It is very easy to see which ones are not translated yet.

The target locale file will be reorganized to use the same resource entries as in base. Any entries that exist in base but not in target will be added to the target locale with a blank value. Any entries that exist in target but not in base will be taken out and save to a Mismatch_timestamp.log located in the same folder as the .exe file.

Click Save Changes before close the window and changes made will be saved to target file. Base file will not be touched.
![worksheet](https://github.com/bretonne/localeManager/blob/master/wiki/localeWorksheet.png)


