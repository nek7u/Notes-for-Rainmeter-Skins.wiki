## How to reduce a cpu and memory usage of Rainmeter skins.

* Define a proper update interval in the [Rainmeter] section. `Update=`
* Use the `DefaultUpdateDivider=-1` in the [Rainmeter] section.
* Remove the unnecessary `measures` and `meters`.
* Use the `DynamicVariables=1` (measures or meters) only when necessary.
* Don't load a lot of high resolution images.

