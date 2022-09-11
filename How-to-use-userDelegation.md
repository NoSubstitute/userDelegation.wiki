# Pull info from the Sheet, and Add, Delete or List delegates

[Copy template](https://docs.google.com/spreadsheets/d/1DQM3g39_C1y1cKvd7E7NtjBtJu_qFgai8X1GYlU3o6Q/copy) to get Sheet with Google Apps Script, then go to [Preparation](https://github.com/NoSubstitute/userDelegation/wiki/0.-Preparation). When you're done, come back here.

Use the _userDelegation_ script menu to _list_, _add_ and _delete delegates_.

Add inbox accounts to list delegates for in column A of sheet _Manage_.<br>
Add a user to column C to which you wish to _Add_ the inbox in column A of sheet _Manage_.<br>
Add a user to column D which you wish to _Delete_ from the inbox in column A of sheet _Manage_.

The result of each action will be added to the sheet _Log_.<br>
When using _List_ and _Add_, the delegated accounts will also be listed in the sheet _Delegated_.<br>
The _Delete_ action only displays its result in _Log_.

The column _Delegates_ on sheet _Manage_ is auto-populated from the list of delegates in the sheet _Delegated_.<br>
When you add more accounts in column A, you will have to copy the formula in B to those new rows.