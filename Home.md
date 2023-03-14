Welcome to the IFCS wiki!


### Patch notes:



v0.99 (Feb 5, 2023)

Crashes fixing:
* Under these circumstances, it will crash:
* After training complete
* After delete category
* Last opened project folder is no more existed.

Improvements:
* Chinese folder in images is supported now! (Still need more test)
* Other minor issues...

**Chinese path and project name will still crash this app!**


v0.98.1 (Dec 16, 2022)
* fix cd error... (ref: https://stackoverflow.com/a/11065668)
* add ASD as hotkeys to play / pause video (A), jump previous frames (S), jump next frames (D)
("space", "up, left, right, down arrows" keys are reserved for ImGui itself, register keys for them may result in conflict)

v0.98 (Dec 16, 2022)
* add import / export annotation data across projects
* fix fish pass count error and add a bunch of widget to control it
* add recent projects
* add content for about / tutorial/license/contact
* fix is ready filter
* fix XXX_6 model options in train panel
* add Merge category to export
* add many minor bugs