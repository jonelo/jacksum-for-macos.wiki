## What is ForkLift 4

[ForkLift 4](https://binarynights.com) is a commercial file manager on macOS. A free trial is available. 

## How to integrate Jacksum/HashGarten

### 1. Run Jacksum for macOS

Install Jacksum for macOS which installs all required binary files.
See also https://github.com/jonelo/jacksum-for-macos?tab=readme-ov-file#installation

### 2. Create some scripts

Since ForkLift does not to support Apple Script, but comes with a proprietary solution, you have to add/edit some scripts manually.

Open ForkLift 4, select "Commands", "Manage Tools ...", and push the + button.

To call HashGarten from ForkLift you can enter suitable values to the dialog box.

<img width="813" alt="Add the calc hash values action to ForkLift's Tool Editor" src="https://github.com/jonelo/jacksum-fbi-macos/assets/10409423/582a7ea6-4847-483f-b0ef-7d358db1ab37">

Press the Save button to store the script. ForkLift 4 stores the short script you entered to a SQLite 3.x database.
Repeat the actions you want for each Tool.

 
| Name of the tool        | Command                                                                                        |
|-------------------------|------------------------------------------------------------------------------------------------|
| 1) Calc Hash Values     | `/Applications/HashGarten.app/Contents/MacOS/bin/jacksum.sh cmd_calc $SOURCE_SELECTION_PATHS`  |
| 2) Check Data Integrity | `/Applications/HashGarten.app/Contents/MacOS/bin/jacksum.sh cmd_check $SOURCE_SELECTION_PATHS` |
| 3) Customized Output    | `/Applications/HashGarten.app/Contents/MacOS/bin/jacksum.sh cmd_cust $SOURCE_SELECTION_PATHS`  |
| 4) Edit Script          | `/Applications/HashGarten.app/Contents/MacOS/bin/jacksum.sh cmd_edit`                          |


When you are done with it, the Tools window should like this:

<img width="813" alt="Manage Tools ..." src="https://github.com/jonelo/jacksum-fbi-macos/assets/10409423/955a2448-043c-4bb6-a6b0-a6f2f2e51b70">

Close that dialog.


#### 3. Use it

And now you can select files and folders in Forklift, and select one of the tools from the "Commands" menu.

<img width="250" alt="Select a menu item from the Commands menu" src="https://github.com/jonelo/jacksum-fbi-macos/assets/10409423/b5e0407f-542c-4e56-8c20-074cadb94736">

From here, HashGarten resp. Jacksum takes over.

<img width="715" alt="HashGarten called from ForkLift 4" src="https://github.com/jonelo/jacksum-fbi-macos/assets/10409423/11728b58-523b-4ebe-a93b-b5ce8d631f97">
