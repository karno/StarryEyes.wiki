# Release Notes
Describing update history.

## 2.9.47 - 14/11/02
Improve general performance.
* Improve timeline performance.
* Improve behaviors in single-line display mode.
* Runtime information is contained in the feedback report.

## 2.9.46 - 14/10/17
Fix problem of connection on Windows Vista.
* Fix: connection fails on Windows Vista.
* Fix: Jumping scroll to top when pixel-base scroll is disabled.
* Check updates on startup.
* Show messages when updates are available.
* Fix some behaviours.

## 2.9.45 - 14/10/15
Fix problem of connection to twitter, and other.
* Fix: any connections were failed due to twitter's api requirement change.
* Fix: user streams reconnection algorithm works not correctly.
* Fix: thumbnail setting is not applied correctly.

## 2.9.44 - 14/09/27
Fix bug of mutes, implement timeline auto-trimming feature.
* Implement function of cleaning old tweets automatically.
* Fix: user timeline could not received due to mute system bug.

## 2.9.43 - 14/09/26
Support multiple image(display only), official mute, and improve performance.
* Support showing multiple image thumbnails.
* Improve performance of preparing timeline.
* Support twitter official mute feature.
* Bundle "Starry Night" theme.
* Implement executing forced GC by clicking uptime label.
* Take measure of preventing freezes of user interface.
* Fix: sentence in URL is not searched when search tweets via search-box.

## 2.9.42 - 14/08/28
Fix account selection problem, etc.
* expand display_url in reply marker and event history view.
* Fix: accounts could not select when any accounts are not bound in tab.
* Fix: crash when unlock auto-selected account.
* Fix: themes are not applied in some controls in detail settings.
* Fix: crash when selecting text, or doing drag drop.
* Fix: improve process when update failed in update agent.

## 2.9.41 - 14/08/26
Improve general performance, slightly reduces memory consumption.
* improve timeline performance, reduce memory consumption.
* improve image-loading performance, improve reliability, reduce memory consumption.
* update theme candidates when theme files are changed.
* Fix: crash bug when sending direct messages.
* Fix: display twice sharp(#) when searching by hashtag.
* Fix: some information is not decoded correctly.
* Fix: themes did not applied in some timeline buttons.
* Fix: selected state was not updated when selected status is removed from timeline.
* Fix: "Always Lock" scroll strategy is not applied.

## 2.9.40 - 14/08/11
Contains improves reliability, bugfixes, display improvements.
* Implement compact multi-line mode.
* Display receiver account information in direct messages.
* Display retweeter's image in retweet.
* Accept tab key to completion in input box.
* Attach image with Ctrl+V when clipboard content is image.
* Add context menu to query editor.
* Improve scroll management.
* Timeout threshold of image become shorter.
* Update dependent libraries.
* Fix: timeline scroll management is buggy in refreshing timeline.
* Fix: description is not annotated correctly in user profile.
* Fix: crash when optimizing database.

## 2.9.39 - 14/08/06
Improve database performance and scroll management.
* Change database access strategy.
* Support in-memory database mode. (Can be changed in high-level setting.)
* Do not notify backfilled tweets as default. (This behavior can be changed in setting.)
* Improve scroll management reliability.
* Fix bug of infinite loading older tweets.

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