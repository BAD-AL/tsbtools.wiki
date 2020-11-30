I noticed that there is interest in 'EVEN' Teams ROMs.

With the help of TSBTool, you can accomplish this editing task very fast (because the format for player attributes in TSBTool is 'comma-seperated').
This process should take less than 7 minutes.

Requirements:
1. TSBTool
1. Excell ( or some other spread sheet program that can read .csv files)
1. WordPad (or any decent text editor)

### Step 1:
Open up Tsbtool, and list the contents of a ROM; Copy the text.

### Step 2:
Paste this text into your text editor.

### Step 3:
Remove the schedule information (at the bottom of the file) and the 'Key' (at the top of the file).

Save this file as a '.csv' file.

Close your text editor.

### Step 4:
Open up your '.csv' file with Excel.

### Step 5:
Choose which team you want all other teams to be like.

Copy the 'Attribute' and sim data information from this team. (columns E - O, rows QB1 - P)

Now go through the file and paste over each team's Attribute and sim data.

Save the file, close excel.

### Step 6:
Now open the file in your text editor.

Notice that Excel inserted a bunch of commas at the end of many lines.

Use the 'Replace' function to get rid of those trailing commas (be sure not to remove the commas in the middle of the lines.

Save the file.

### Step 7:

Open up TSBTool, select an input rom.

Paste in the contents from your text editor into TSBTool.

On TSBTool select 'Apply To Rom'.

Done.