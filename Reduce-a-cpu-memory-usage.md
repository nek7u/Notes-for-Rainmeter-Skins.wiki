## How to reduce a cpu/memory usage while creating a Rainmeter skin.

* Define a proper update interval in the [Rainmeter] section. `Update=`
* Use the `DefaultUpdateDivider=-1` in the [Rainmeter] section.
* Remove the unnecessary `measures` and `meters`.
* Don't use a lot of `DynamicVariables=1` in the measures or meters.
* Don't load a lot of high resolution images.
