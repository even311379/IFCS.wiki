Welcome to the IFCS wiki!


### Patch notes:

v1.02 (Mar 14, 2023)

* add progress bar when generating training set
* force deleting loading video tasks when loading new video, could prevent crash bugs
* fix changing project will result in weird layout
* New Feature: you can train on existing models now.
* Use relative path instead of absolute path in "annotation.yaml" now
* Force delete weird "/" at end of project path
---

v1.01 (Feb 18, 2023)

* App position and size will be saved after close.
* Expose video play performance settings to users.
* Fix more on video play process, it should crash less now?
* Fix move frame crash.
* increase hot keys (A, S, D, W, E) available zone
* Fix analysis error due to bad regex search
---

v1.0 (Feb 15, 2023)

* Performance issue fixed now. (Save is needed to save the performance issue!)
---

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
---

v0.98.1 (Dec 16, 2022)
* fix cd error... (ref: https://stackoverflow.com/a/11065668)
* add ASD as hotkeys to play / pause video (A), jump previous frames (S), jump next frames (D)
("space", "up, left, right, down arrows" keys are reserved for ImGui itself, register keys for them may result in conflict)
---

v0.98 (Dec 16, 2022)
* add import / export annotation data across projects
* fix fish pass count error and add a bunch of widget to control it
* add recent projects
* add content for about / tutorial/license/contact
* fix is ready filter
* fix XXX_6 model options in train panel
* add Merge category to export
* add many minor bugs
---