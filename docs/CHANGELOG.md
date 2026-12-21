Changelog
=========

1.2.0 (Unreleased)
------------------
- Enh: "Best answer" is a success badge of the core 1.20 instead of an accent one (humhub/humhub#8894)
- Enh: Cards instead of Bootstrap 3 panels, sizes in rem and the text styles of the core 1.20 (humhub/humhub#8777)
- Enh: Dark mode: hard-coded greys and light backgrounds became colour tokens of the core (humhub/humhub#8710)
- Enh: Colour tokens of the core 1.20 instead of the deprecated ones (humhub/humhub#8707)
- Enh: Compatibility with the notification API of the core 1.20 (humhub/humhub#8576)
- Enh: Menu, stream and icon classes of the core 1.20 instead of the deprecated ones, Tabler icon names
- Fix: Followers of the Space and mentioned users got two notifications for a new question
- Fix: Separate the unit test base class from the Codeception actor for PHPUnit 11 compatibility

1.1.6 (November 4, 2026)
------------------------
- Fix #55: Missing access checks in answer actions; XSS in answer author name; Answer deletion via GET; Answers accepted on archived questions

1.1.5 (October 13, 2026)
------------------------
- Fix #54: Extra spaces around the answer count in buttons ("( 2 )") caused by the flex layout of buttons in 1.19

1.1.4 (October 4, 2026)
-----------------------
- Fix: Refined answer form handling

1.1.3 (June 18, 2026)
---------------------
- Fix #51: Remove deprecations

1.1.2 (March 9, 2026)
---------------------
- Fix: Cancel button color (danger -> light) and position
- Enh #39: Improved Module Test GitHub Actions
- Enh #40: Implemented `module-coding-standards`
- Fix #45: Fix translation messages
- Fix #49: Fix labels encoding

1.1.1 (August 9, 2025)
----------------------
- Fix: Migration to Bootstrap 5
- Fix #25: Update module resources path

1.1.0 (July 26, 2025)
---------------------
- Enh #29: Enable the feature to move a content to another space
- Enh #32: Migration to Bootstrap 5 for HumHub 1.18

1.0.7 (October 16, 2024)
------------------------
- Enh #26: Use PHP CS Fixer

1.0.6 (March 3, 2023)
------------------------
- Fix #21: Space configuration checks permissions insufficiently

1.0.5 (October 20, 2023)
------------------------
- Fix #18: Add migrations uninstall

1.0.4 (September 22, 2023)
--------------------------
- Enh #17: Tests for `next` version
- Enh #8: Add notifications about new question and answered to own questions

1.0.3 (September 19, 2023)
--------------------------
- Fix #11: Changed Form Sort Order

1.0.2 (September 18, 2023)
--------------------------
- Fix #10: Use absolute URL for answer permalink

1.0.1 (September 18, 2023)
--------------------------
- Fix #6: Fix error on delete a question

1.0.0 (September 7, 2023)
-------------------------

Initial Release
