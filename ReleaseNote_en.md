# Release Notes
Describing update history.

## 2.9.38 - 14/08/03
Contains various bug fixes and improve reliability.
* You can revert to default consumer key. (account number cap is appled when revert.)
* Minus value (e.g. `-1`) is supported in query.
* Fix: Switching tab is too slow when using `@user` notation in query.
* Fix: Could not build timeline properly when using list notation (e.g. `[@user]`).
* Fix: Account link was not shown correctly in user profile.
* Fix: Same message is displayed when failed loading user-dependent information(timeline, following, followers, ...)
* Fix: Setting of mute blocking user is not applied correctly in startup.
* Fix: First under bar is missing in tag-bind button.
* Fix: Wallpaper transparency setting was not configurable when transparency value is high.
* Add scroll preferences (Animations, Item-base Scrolling).
* Improve display of dependency libraries.
* Improve scroll lock behavior.

## 2.9.37 - 14/06/06
Contains new options for input suggestions, and various bugfixes.
* Fix failed starting after crashing during database migration.
* Cleaning up relation (follow/follower/etc) information after removing accounts.
* Fix crashing when deleting assign in key assign editor.
* Fix displaying of key assign editor.
* Improve behavior of disposing timeline object.

----

older history is currently not available yet.

please reference: [Release Note(JA)](ReleaseNote)