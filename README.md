Welcome to Device capabilities.

If you want to help with translation, please see the .translation folder.
_________________________________________________________________________

New: Fully Customisable Virtual Device!
See the topic for examples.

Create a device and configure it yourself:
* Textual Status on Device Tile in Mobile App setable through flows.
* Custom uploadable icons can be set as capability icon.
* Have the Device Tile function as a Pushbutton (staying light/dark after clicked) but set Dark/Light on the Tile as status from a flow.
* 10 Numbers, Texts, Yes/No's, Buttons and Cameras can be add_devices.
* Hide device tile button from the device itself.

And 

A flow to retrieve the User and Client from the Insights from x minutes ago (can be zero for now).
Example: Retrieve the value from LivingRoom for Temperature from 30 minutes ago.

Or

Set capabilities of device's per zone, for example open or close all curtains in a certain zone, including (or not) the subzones, of a certain brand or devicetype.
Also listens for capabilities of which there are no triggers from the app developer and gives you tokens with the User and Client (App) which activated/changed the capability value.
And a condition able to set a capability and wait for a specific "error".

Now also a new actioncard, which retrieves the value from a capability from a device from [numberof] minutes ago (including the User and Client which changed the value).

And an App has started card (When) and an App is running card (And).

Example: Set curtain.windowcoverings_set To 0 in Home including subzones (Yes).
This will close all curtains in the Home and subzones. Setting it to 1 will open all curtains.

Example: Listen (watch) from Vacuumcleaner1 for bin_full
The flow will be triggered when a device called Vacuumcleaner1 has the capacity bin_full changed.
Check the value for true and send a notification to your phone to know when the vacuumcleaner bin is full.

Example: Set SamsungFrameTV.onof to True and wait for error: Powered on already...
The flow will continue after the TV has been turned ON. So no more flows with delays for waiting for TV or Coffeemaker to turn on.

Example: Retrieve the value from LivingRoom for Temperature from 30 minutes ago.

## Changelog

- **3.1.3** - Reduced app download size.
- **3.1.2** - Updated dependencies.
- **3.0.9** - Changed sourcecode and issues from Bitbucket to GitHub.
- **3.0.8** - Resolved: Icon could be set for Button ShowAs types, which could not be set.
- **3.0.7** - Resolved: Minor bugs.
- **3.0.6** - Resolved: Fixed startup false triggers.
- **3.0.5** - Resolved: Small bugfixes.
- **3.0.3** - Resolved: A bug when changing button1 would reset other buttons names.
- **3.0.2** - Resolved: A (new) bug which generated errors while editing a newly created AVD.
- **3.0.1** - Improved: Added support for BLL-coding in AVD Set Text and Set Status.
- **3.0.0** - Improved: New design, images and logo's.
- **2.18.5** - Improved: Translations.
- **2.18.2** - Bugfix: Small AVD bug.
- **2.18.1** - Bugfix: Removing a field1 would remove all field1* like, number10 and number11.
Also resolved a bug for importing TEF (Flows).
- **2.18.0** - Improved: Fields can now be ordered/sorted.
Numbers decimals, steps, min and max has been synced with each other.
When changing a fieldname, the settings are not reset.
- **2.17.8** - Resolved: Styling bug on AVD creation templates view.
- **2.17.6** - Improved: Added a Set Lists to Tag flowcard.
- **2.17.5** - Improved: Added reflection for (custom)lists.
- **2.17.4** - Improved: Small bug fixes.
- **2.17.3** - Updated: Added a condition (And) flowcard for lists.
- **2.17.1** - Updated: Resolved bugs concerning Custom Lists.
Also translated into all supported languages.
- **2.17.0** - Updated: You can now create Custom Lists / Pickers through the App Settings.
Resolved some bugs and improved the settings UI.
- **2.16.4** - Updated: All new devices classes and capabilities.
- **2.16.3** - Resolved: Fixed getting insights for measure_power.
- **2.16.2** - Resolved: Not all Flow Exchange(r) and AVD Templates would load correctly.
- **2.16.1** - Resolved: Some bugs with the new homey-api.
- **2.16.0** - Updated: Homey-api to 3.11.3.
Added option for cumulative for meter_gas, meter_water and meter_power.
Cumulative is now a base device property and no longer a capability property.
Added cumulativeImportedCapability and cumulativeExportedCapability for meter_power.
Added all classes and capabilities (ShowAs) dynamicly (in your own language).
- **2.15.4** - Updated: Homey-api.
- **2.15.3** - Bugfixed: Homey-api v3 issues.
- **2.15.2** - Improved: More default reflection calculations.
Deprecated the Status Indicator Field and placed multiple messages about the field and howto set a status indicator.
- **2.15.1** - Improved: AVD Pickers/lists can now be set to change Only Through Flows.
Bugfixes
- **2.15.0** - Improved: Complete rewrite for homey-api v3.
- **2.14.9** - Added: Multiple pickers.
- **2.14.8** - Added: When capability has been a certain value for a period Flowcard now has a Contains condition.
- **2.14.7** - Added: Pickers: Off, Running, Finished (Not emptied), Finished; Present, Away, Coming Soon; Home, Away, Sleep, Vacation.
- **2.14.6** - Improved: Set value for AVD flowcards will have Execute flowcards (When) selected as default.
- **2.14.5** - Resolved: Some AVD triggering bugs.
- **2.14.4** - Added: Flowcard: Set BLL Expression for AVD fields.
Improved: Field names in selectarguments of flowcards.
Added: Retrieve insights through device and capabilties TAGs/text.
- **2.14.3** - Added: Set Textfield from AVD now supports BLL Coding.
- **2.14.2** - Added: Set Textfield from AVD now supports BLL Coding.
- **2.14.1** - Resolved: The When [capability] is [x] for a certain period flowcard still had a bug which is resolved.
- **2.14.0** - Resolved: The When [capability] is [x] for a certain period flowcard had multiple bugs which are resolved.
- **2.13.19** - Resolved: The When [capability] is [x] for a certain period flowcard triggered wrongly when the app got updated. This has been resolved.
- **2.13.18** - Resolved: Empty AVD settings when class is invalid
Speedup the Virtual Device Set Expression field selector
Added: API to set the fieldname.
- **2.13.17** - Added custom pickers: Auto, Cool, Dry, Fan.
- **2.13.16** - Improved: The custom icons are now shown in the AVD setting screen in a dropdown with the (optionally changed) icons in it.
- **2.13.15** - Improved: The custom icons are now shown in the AVD setting screen in a dropdown with the (optionally changed) icons in it.
- **2.13.14** - Improved: The new Status Indicator Unit Reflect field is now multiline.
- **2.13.13** - Bugfixes: Button 1 can now have a icon.
Buttons with CreateFlowcards checked cannot have icons set (never worked and not possible).
- **2.13.12** - Added: Status Indicator Unit can now be configured in the AVD Settings with Reflect.
Bufixed Set Status flowcard.
- **2.13.11** - Added: Status Indicator Unit can now be configured in the AVD Settings with Reflect.
- **2.13.10** - Added: Status Indicator Unit can now be configured in the AVD Settings with Reflect.
- **2.13.9** - Added: App ID and Device Type tokens to the flowcard: Device became available.
- **2.13.8** - Bugfixed: Startup of AVD's wend wrong if some Reflect devices didn't exist anymore.
- **2.13.7** - Bugfixed: Optional arguments for the Device Becaume (un)available flowcards didn't work correct.
- **2.13.6** - Bugfixed: Dummy cards for HomeyScript for the HP2023.
- **2.13.5** - Bugfixed: Dummy cards for HomeyScript for the HP2023.
- **2.13.4** - Description: Better description for the new flowcard When [...] execute mode.
- **2.13.3** - Re-fixed: Numbers ShowAs Sensor (Default) can be set to create Flowcards again.
Removed the new option Sensor (status): Use Sensor (default) with CreateFlowCards checked.
- **2.13.2** - Improved: Reduced memory usage.
- **2.13.1** - Added: Each number field can now be used as an free field status indicator by setting ShowAs: Sensor (Status).
Now with Icon option and multiline for Units.
- **2.13.0** - Added: Each number field can now be used as an free field status indicator by setting ShowAs: Sensor (Status).
- **2.12.0** - Added: New Flowcard: When [[device]].[[capability]] is [[condition]] [[value]] for [[time]] [[unit]], execute [[trigger]].
This card will execute when a certain capability from a device has been a certain value for a specific period.
- **2.11.11** - Bugfixed: AVDs not starting up if reflect-devices are not available.
- **2.11.10** - Bugfixed: After saving an AVD, the Reflect-Chronograph would be shown empty.
- **2.11.9** - Removed a now useless notification.
- **2.11.8** - Resolved: Templates loading made the app crash.
- **2.11.7** - Resolved: There were some issues with default and prefixed lists, and switching between them. It has now been resolved.
- **2.11.6** - Textual fixes.
- **2.11.5** - Bugfixes: Reflection for single device bug.
- **2.11.4** - Text change: Create Flowcards is renamed to "Create Real field and Flow Cards".
Bugfixes: Avd Settings.
- **2.11.3** - Bugfixed: React is would automaticly clear it's value after opening the Settings.
- **2.11.2** - Improved: React is only visible when there are setable properties selected under reflection.
- **2.11.1** - Text change: The React: "Yes, but not from devices updates" is renamed (just textual) to: Yes.
- **2.11.0** - Bugfixed: Having one wrong AVD (or dependent device in reflection) will not let other the AVD crash or become unavailable.
- **2.10.20** - Added custom pickers: Automatic, Always-on; Open, Stop, Close.
- **2.10.19** - Changed: The connection with Chronograph, updated both apps to save resources.
- **2.10.18** - Removed: Reflection Debounce option, it's now always set to 250ms by default. And minor bugfixes.
- **2.10.17** - Removed: React option Yes.
- **2.10.16** - Improvements: Reflection: Devices.
- **2.10.15** - Bugfixed: Reflection: Devices.
- **2.10.14** - Bugfixed: Reflection: Devices, resolved a loop.
- **2.10.13** - Improved: Reflection: Devices, almost ready for release.
- **2.10.12** - Improved: Reflection: Devices, almost ready for release.
- **2.10.11** - Improved: Reflection: Devices, ready for release.
- **2.10.10** - Improved: Reflection: Devices, seems about ready for release.
- **2.10.9** - Improved: Reflection: Devices.
- **2.10.8** - Improved: Reflection: Devices.
- **2.10.7** - Improved: Reflection: Some small bugfixes and timestamp handling on hp2019 and before models.
- **2.10.6** - Added: Reflection: You can now add multiple devices as one reflection, thus: grouping, without flows!
- **2.10.5** - Added: Reflection: you can now add multiple devices as one reflection, thus: grouping!
- **2.10.4** - Added: Reflection: you can now add multiple devices as one reflection, thus: grouping.
- **2.10.3** - Bugfixed: A few HP2023 specific issues resolved.
- **2.10.2** - Bugfixed: Some crash reports.
- **2.10.1** - Bugfixed: TEF including flows created from AVD failed on HP2023.
- **2.10.0** - Added: Optionally included the Better Logic Library and Chronograph App, to reflect it's values in AVDs: Chronographs and Variables can now be directly reflected on AVD fields without needing flows. Also, bugfixing for and extensive testing on the HP2023.
- **2.9.29** - Notification: Next update will optionally include the Better Logic Library and Chronograph App, to reflect it's values in AVDs.
- **2.9.28** - Bugfixed: Set devices with class/brand/etc should now work for everyone.
- **2.9.27** - Improved: Retrieve Flows containing [x] results are now sorted on name.
- **2.9.26** - Improved: Retrieve Flows containing [x] results can now be flatten.
- **2.9.25** - Improved: Retrieve Flows containing... now returns the flows itself as arrays also.
- **2.9.24** - Improved: Updated, added and removed a (text-)tag(s) on the retrieve insights flowcard and some bugfixes for HP2023.
- **2.9.23** - Added: 2 Pickers: Heating, Cooling, Off and Automatic, Electricity, Gas, Off. Also, one breaking change for picker Auto, On, Off: The values are now all lowercase.
- **2.9.22** - Bugfixed (everything works again): Back to Athom-api to resolve the issues of Homey-api.
- **2.9.21** - Bugfixed: Resolved issues with TEFs not loading at all.
- **2.9.20** - Bugfixed: Autocomplete Apps showed empty lists.
- **2.9.19** - Bugfixed: Autocomplete Devices showed empty lists.
- **2.9.18** - Bugfixed: AVD.
- **2.9.17** - Added: Picker: Automatic, On, Off.
- **2.9.16** - Bugfixed: Back to the old homey-api.
- **2.9.15** - Bugfixed: Icons.
- **2.9.14** - Added: Picker: Auto, Low, Medium, High, Turbo.
- **2.9.13** - Changed: Get Flows returns an array instead of object (for use with npm's jsonpath).
- **2.9.12** - Improved: Translations and further HP2023 support (TEF).
- **2.9.11** - Improved: Creation of an AVD UI.
- **2.9.10** - Improved: Creation of an AVD UI.
- **2.9.9** - Improved: Creation of an AVD UI.
- **2.9.8** - Improved: Creation AVD UI.
- **2.9.7** - Improved: Creation AVD UI.
- **2.9.6** - Bugfixed: 2.9.5 had a new bug that would not save icons.
- **2.9.5** - Bugfixed: Create new AVD wouldn't save fields sometimes.
- **2.9.4** - Resolved: Loading Templates from Forum made the App hang and crash. Also resolved Settings/Repair layout issues.
- **2.9.3** - Fixed: Solar Value for Picker: EVCC.io.
- **2.9.2** - Fixed: Values for Picker: EVCC.io.
- **2.9.1** - Added: Picker: EVCC.io.
- **2.9.0** - Added: API call to change value from AVDs through HS/Api: await dcApp.apiPost('setvalue', {device:'Day-number', field:'number1', value:20}).
- **2.8.14** - Bugfixed: Importing TEF's with Chronograph.
- **2.8.13** - Bugfixed: Resolved various reported bugs.
- **2.8.12** - Bugfixed: Insight for 0 minutes duration was not updated correctly.
- **2.8.11** - Bugfixed: Negative duration in Retrieve insights card for number-insights.
- **2.8.10** - Added: Filter the default icons (wait till the are all loaded!), debounce added.
- **2.8.9** - Added: Filter the default icons (wait till the are all loaded!).
- **2.8.8** - Changed: The automaticly generated Store Urls for Used apps in topic posts are now international.
- **2.8.7** - Added: DeviceName and DeviceID tags to the Watch cards.
- **2.8.6** - Bugfixing: Watch not loading autocomplete/list.
- **2.8.5** - Added: The in total 2016(!) Font Awesome icons (Regular, Solid and Brands) to the default icon set.
- **2.8.4** - Added: Some error logging.
- **2.8.3** - Added: Duration and ChangedOn tags to Retrieve Insights flowcard.
- **2.8.2** - Improved: Remove device icon after removal.
- **2.8.1** - Improved: TEFs will have colors on the Community Forum (any topics) :) .
- **2.8.0** - Improved: TEFs will have colors on the Community Forum (any topics) :) .
- **2.7.28** - Improved: TEFs will have colors on the Community Forum (any topics) :) .
- **2.7.27** - Improved: TEFs will have colors on the Community Forum (any topics) :) .
- **2.7.26** - Improved: TEFs will have colors on the Community Forum (any topics) :) .
- **2.7.25** - Improved: The Flow Exchange(r) and added support for BetterLogic and Countdown.
- **2.7.24** - Improved: The Flow Exchange(r).
- **2.7.23** - Added: App icons and icons from the Virtual Devices App.
- **2.7.22** - Added: Picker: Schedule, Until, Manual, Off Until, Off.
- **2.7.21** - Added: Contribution options: Patreon and GithubSponsors (with PayPal already available).
- **2.7.20** - Bugfixed and Improvements.
- **2.7.19** - Bufixed.
- **2.7.18** - Added. Lists/Pickers/Dropdowns fields can now be added. With default lists like Alarm State (for Heimdall).
- **2.7.17** - Bugfixed.
- **2.7.16** - Added: Countdown (create new during import) support for TEFs.
- **2.7.15** - Improved: Flowcard descriptions.
- **2.7.14** - Added: A new Actioncard (Then-card) to set a Camera Image from a Image (drop)token / tag.
- **2.7.13** - Bugfixed.
- **2.7.12** - Improved: Reduced install size with about 10%.
- **2.7.11** - Bugfixed: Watchers.
- **2.7.10** - Improved: Added default icons and some bugfixes.
- **2.7.9** - Improved: Added default icons and some bugfixes.
- **2.7.8** - Improved: More German translation.
- **2.7.7** - Added: Get Flows with All (devices/zones/apps/variables) in it, fitlered by names or IDs.
- **2.7.6** - Added: Get Flows with All (devices/zones/apps/variables) in it, fitlered by names or IDs.
- **2.7.5** - Added: Get Flows with All (devices/zones/apps/variables) in it, fitlered by names or IDs.
- **2.7.4** - Improved: More German translation.
- **2.7.3** - Improved: Minor UX changes.
- **2.7.2** - Improved: Translations.
- **2.7.1** - Bugfixed.
- **2.7.0** - Improved: Flow Script creation at the end of AVD creation from template.
- **2.6.86** - Improved: German Help/Question Topics for AVD and for The Flow Exchange(r).
- **2.6.85** - Added: German Help/Question Topics for AVD and for The Flow Exchange(r).
- **2.6.84** - Reduced: Default Icons file further reduced.
- **2.6.83** - Added: Set All Field/Fields to all Set cards (set Number has an All Numbers, etc.).
- **2.6.82** - Temp Fix: Longer titles for Device Setting/Creation views to have Tablets show a normal view.
- **2.6.81** - Added: Write [avd] in diagnostic.
- **2.6.80** - Bugfixed.
- **2.6.79** - Bugfixed: Import of TEF.
- **2.6.77** - Added: TEFs can be imported through text while creating a new AVD.
- **2.6.76** - Improved: Device replacement filtering.
- **2.6.75** - Added: Condition: All devices are !{{|un}}available ([[brand]], [[devicetype]]).
- **2.6.74** - Added: Device available changed (Any device became un/available).
- **2.6.72** - Added: More Dutch translations.
- **2.6.71** - Added: App Trigger Card: Zone in/activated, with Zone ID, Name and status.
- **2.6.69** - Memory improvement.
- **2.6.68** - Added to AVD: Disable Zone Activity.
- **2.6.67** - Added: Templates source AVD and TFE: German/Deutch.
- **2.6.66** - Added: Templates source: German/Deutch.
- **2.6.65** - Added: Templates source: German/Deutch.
- **2.6.64** - Added: Templates source: HCS.
- **2.6.63** - Added: You can choose a source for Templates.
- **2.6.62** - Added: AVD created from template remembers the template id and topic.
- **2.6.61** - Changed: Startup.
- **2.6.60** - Changed: Flows by default selected as include for AVDs export.
- **2.6.59** - Improved: TEF files.
- **2.6.58** - Improved TEF files.
- **2.6.57** - Bugfixed.
- **2.6.56** - Bugfixed.
- **2.6.55** - Bugfixed.
- **2.6.54** - Improved: AVD TEFs without Device cannot be used.
- **2.6.53** - Improved: TEF files have some more info.
- **2.6.52** - Resolved: Icon group label is displayed again at AVD creation.
- **2.6.51** - Resolved: Custom Icons not preloaded after install/update.
- **2.6.50** - Bugfixed: Flows not showing in App Settings.
- **2.6.49** - Improved: Variable pre-selection.
- **2.6.48** - Resolved: Variable creation fully resolved.
- **2.6.47** - Resolved: A bug where flows variables are not correctly created as droptokens.
- **2.6.46** - Resolved: A bug where flows variables are not correctly created.
- **2.6.45** - Resolved: A bug where flows where not having correct lines.
- **2.6.44** - Resolved: A bug where users dont use App flowcards yet, don't see flows in the Export.
- **2.6.43** - Added: Slider to numbers ShowAs.
- **2.6.39** - Added: Slider to numbers ShowAs.
- **2.6.37** - Improved settings.
- **2.6.34** - Resolved some issues and improved Templates view and filters.
- **2.6.33** - Resolved: Issue with the Listener card.
- **2.6.32** - Resolved: Creating AVD from templates was sometimes not activating the creation of fields.
- **2.6.30** - Added Flow Card: Set Name of Field.
- **2.6.27** - Added like button to templates.
- **2.6.26** - Improved Goto Topic text.
- **2.6.25** - Improved Goto Topic text.
- **2.6.23** - Bugfix.
- **2.6.22** - Improved: Templates, AVD Settings and App Settings views.
- **2.6.15** - Improved: Template readings.
- **2.6.12** - Added: Templates from the Community Forum Topic for AVDs.
- **2.5.4** - Added: Templates from the Community Forum Topic.
- **2.4.20** - Bugfixed.
- **2.4.16** - Changed: All default icons are now compressed into one single file and only on an App update, it will extract them and place them in ./userdata/defaulticons/.
- **2.4.12** - Added: The Flow Exchange(r).
- **2.3.18** - Added: Share Your Device now (can) include flows.
- **2.2.11** - Improved: Device Repair is the new Device Settings.
- **2.2.4** - Improved: Device Repair is the new Device Settings (language done).
- **2.2.3** - Improved: Device Repair is the new Device Settings (Saving works).
- **2.2.1** - Improved: Device Repair is the new Device Settings (in development).
- **2.1.0** - Improved: Device Icons are per device and can be changed later.
- **2.0.14** - Improved: Device Settings
- **2.0.13** - Added: App Flowcard: Execute Expression (as tokens)
- **2.0.11** - Added: Classes
- **2.0.10** - More Memory Improvement
- **2.0.9** - More Memory Improvement (v1.0 App Parts)
- **2.0.8** - Memory improvement (v1.0 App Parts)
- **2.0.6** - Added Customisable Advanced Virtual Device and some new flowcards, bugfixed
- **2.0.5** - Added Customisable Advanced Virtual Device and some new flowcards
- **1.9.91** - Added Number Show as, and More Button Show as options
- **1.9.87** - Bugfixed
- **1.9.85** - Buttons are finished
- **1.9.84** - Bugfixed
- **1.9.81** - Added custom icon to settings for capabilities
- **1.9.79** - Added custom icon to Virtual Devices
- **1.9.78** - Bugfixed button Show as dropdown and others
- **1.9.76** - Added image upload in settings for icons
- **1.9.75** - Added camera and many more
- **1.9.74** - Bugfixed
- **1.9.73** - All fields 10 times
- **1.9.63** - Great speed improvements on backside.
- **1.9.62** - Bugfixed
- **1.9.9** - Added Set Field to Expression card and Javascript Functions to Settings page
- **1.9.3** - Added Unactivate, activate (flow cards), warning and unsetwarning cards (device cards)
- **1.9.2** - Testing rebuild of Virtual Device
- **1.5.4** - Added flowcard to set text in virtual button icon indicator
- **1.5.2** - Added button capability to Virtual devices, so you can use it as trigger for a flow
- **1.5.1** - Added Virtual device with text, number and yes/no capability which you can set through flowcards
- **1.4.5** - Added optional Brand and Device Type to Set [capability] per [zone] cards and improved hints
- **1.4.2** - Added condition Is App Running and improved coding for performance
- **1.4.1** - Added an App has started card (When)
- **1.4.0** - Added an App has started card (When)
- **1.3.6** - Improved Store tags
- **1.3.5** - Changed newly added Deviceclass to DeviceClass for future development
- **1.3.4** - Bugfixed
- **1.3.3** - Reduced Memory Usages and Improved Speed in Flow Editor
- **1.3.1** - Added Mass Set cards for number, enum and free-from json; also improved mass execution speed
- **1.2.1** - Improved results for: Retrieve insight/log from a capability from a device
- **1.2.0** - New: Retrieve insight/log from a capability from a device
- **1.1.0** - Improved tokens (including User and Client/App) for watch/listener
- **1.0.4** - Improved flowcards
- **1.0.2** - Updated readme
- **1.0.1** - Improved json
- **1.0.0** - Added a condition able to set a capability and wait for a specific "error"
- **0.3.0** - Added source to manifest and shows only getable capabilities for trigger
- **0.2.3** - Example explanation added for clarification
- **0.2.2** - Fixes for publishing
- **0.2.1** - Build for SDK3
- **0.1.3** - Changed category
- **0.1.2** - Textual fixes
- **0.1.1** - Small fixes
- **0.1.0** - Nothing new yet
