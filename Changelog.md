0.8.0
* Added User Profile Sync monitoring for SharePoint 2010/2013 FIM service
* Added CPU monitoring
* Added html encoding for Email notification
* Some unit test bug fixes and coverage work

0.7.0
* Added monitoring for server memory (free + total)
* Removed Credential for Pushbullet, using Header directly instead

0.6.2
* Fixed ordering of output columns (in email etc.)
* Removed hard-coded hard drive space threshold
* Refactored tests to take in 'PoShMonConfiguration' instead of individual parameters
* Removed an unnecessary function
* Sorting database output by size (Desc)

0.6.1
* Improved global exception handler (try/catch) to handle initial exceptions.
* Added more tests
* Refactored internal Notification code

0.6.0
* Adding Office 365 Teams notification output

0.5.1
* Fixing Pushbullet notification output

0.5.0
* Added Pushbullet support and some additional unit tests.
* Also improved description in module itself.
* Also see the GitHub project page for basic help tutorial

0.4.0
* Changed configuration approach minor bug fixes

0.2.0
* Initial public release (PSGallery)