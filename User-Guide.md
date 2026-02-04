
## Startup

On startup, Aurora scans your Applications folder to see which version of Logic you have installed (this is because the 'Creator Studio' version of Logic 12 stores I/O label data in a different location to every other version for some reason). 

 - If Aurora detects that multiple versions of Logic are installed, it will ask you to select the version that should be integrated with Aurora. 
 - If Aurora detects that no version of Logic is installed, it will display a warning. 
 - If you only have one version of Logic installed, Aurora will recognize which version it is automatically.
 
Aurora then attempts to link with the following files and/or folders on your system:
 
- ~/Library/Preferences/com.apple.logic10.plist (this is where Logic 10/11/12 stores I/O labels)

- ~/Library/Preferences/com.apple.mobilelogic.plist (this is where the 'Creator Studio' version of Logic 12 stores I/O labels)

- ~/Library/Preferences//KVR Studio Manager.settings (this is where KVR Studio Manager data is stored)

- ~/Music/Audio Music Apps/Databases/Tags (this folder is where custom name/category data is stored for Audio Units)

These are the only four locations on your system that Aurora ever talks to (aside from normal app data storage within ~/Library/Application Support/Aurora). **Be aware that Aurora will write changes to the above files and folders directly as part of normal operations.**

If linking is successful, Aurora will then immediately scan and import all of the relevant data required for the software to run.
<br>
<br>

_________________________

## Plugin Table (inc. Search and Buttons)

<img width="979" height="242" alt="Docs1" src="https://github.com/user-attachments/assets/ab8e4c92-1f6b-45d3-95b3-51988a2c7b20" />

### Search

The search [1] function allows you to filter plugins displayed in the Plugin Table. It can search through any of the following strings simultaneously:

 - Name
 - Custom Name
 - Short Name
 - Developer
 - Version
 - Install Data
 - Tags
 - Notes

### Action Buttons

To the right of the search bar are several action buttons that can perform launch tasks / app operations quickly. From left to right, they are as follows:

 - Launch Logic [2]
 - Launch KVR Studio Manager (this button is only visible if KVR Studio Manager is linked) [3]
 - Sync with KVR Studio Manager (this button is only visible if KVR Studio Manager is linked) [4]
 - Show/Hide Custom Plugin Names (this affects the 'Plugin' column only, see below) [5]
 - Export to CSV (this exports the currently visible table as a CSV file) [6]
 - Refresh Plugins (this triggers a re-sync with the 'Tags' folder) [7]

Hovering over an action button will display a tooltip.

### Show/Hide Custom Plugin Names

When Custom Plugin Names are toggled on (set to show), they will replace the standard plugin names within the plugin column of the table. This column is sortable alphabetically based on whatever is currently being displayed. 

The reason I implemented custom plugin names to be displayed in this way (rather than having them in a separate column) was purely a UI decision - one less column. Also, many Logic users I've spoken to are so used to their custom names that having to see/work with the original names becomes a distraction.

#### Export to CSV

Upon selecting Export to CSV, you are presented with a window asking which fields you'd like to include in the exported table. Once you hit the 'Export' button, the CSV is exported to a location of your choosing. Note - this function exports whatever plugins are currently visible within the table (i.e. you can export search results).

### Columns

The following columns are sortable alphabetically by clicking on the column header:

- Plugin [8]
- Short Name [9]
- Developer [10]
- Install Date (sorting for this column needs to be changed to 'by date' in a future update) [11]

The Install Date column lists the date that the .component file was first seen in the /Library/Audio/Plug-Ins/Components folder by macOS. This means it's likely that updating a plugin will cause the Install Date column to show the date of the most recent update, rather than the first time any version of that plugin was installed (as the .component file is almost always overwritten).

One limitation regarding columns - custom names and short names cannot be inline edited (like they can in Logic Plug-in Manager). This is by design; because custom names need to be shown/hidden in a single column, it wouldn't be UX-friendly. They are instead fully editable in the Detail View. 

### Badges

Various badges can be displayed next to plugin names depending on it's status:

- NEW - Installed or updated within the last 7 days.
- Up-to-Date - Installed plugin version matches the latest version listed by KVR Studio Manager.
- Update Available - A newer version of the plugin is available for download (according to KVR Studio Manager).
- Can't Sync - Plugin can't by synced with KVR Studio Manager (various reasons for this; usually it means it isn't in the KVR database).
<br>

## Detail View (More Info Panel)

<img width="549" height="1084" alt="Docs2" src="https://github.com/user-attachments/assets/1d6d5c3a-fc65-4bac-a66e-147b6fcf92d4" />

The Detail View contains several panels providing more information regarding the currently selected plugin.

### Info

The Info panel contains the following basic information:

- Type [12] - The plugin type as defined in the audio unit metadata (consolidated to 'FX' and 'Instrument').

- Version [13] - The version of the plugin installed on the system.

- New Version Available [14] - The latest version of the plugin available to download.

- Update Now [15] - This opens a link defined by KVR Studio Manager (usually the developer website but sometimes a direct download link).

- Installed [16] - The install date of the plugin.

- First Seen by App [17] - The date the plugin was first scanned by Aurora.

- Show Path To File [18] - Expandable dropdown containing the path to the .component file.

Note that 'New Version Available' and 'Update Now' ONLY display if: 

1. KVR Studio Manager is linked to Aurora.
2. A newer version of the selected plugin is available to download.

### Set or Remove Custom Names

You can set both Custom Names [19] and Short Names [20] for plugins using these two fields. When either 'Save' [21] or 'Remove' [22] are clicked, changes are written directly to Logic (no sync required).

### Logic Categories

You can use the dropdown menu [23] to assign a plugin to one or more 'Logic Categories' - these are the same custom categories that you can manually create and manage within Logic Plug-In Manager. Selecting a category via the dropdown will automatically write the change to Logic (no sync required). You can also assign a plugin to a Logic Category by dragging and dropping it from the Plugin Table onto a Logic Category in the Sidebar (see Sidebar section for extended functionality).

### Tags & Notes

Tags & Notes [24] are internal plugin organization tools (they don't sync with Logic). They can be added and removed in this section. You can also assign a plugin a pre-existing Tag Category by dragging and dropping it from the Plugin Table to a Tag Category in the Sidebar (see Sidebar section for extended functionality).

### Reveal in Finder

Reveal in Finder [25] opens a Finder window with the location of the selected plugin.
<br>
<br>

## Sidebar

<img width="270" height="800" alt="Docs3" src="https://github.com/user-attachments/assets/a59d6b39-8919-48f1-ba38-e21f5187ecf6" />

The sidebar contains various Plugin Table filters, as well as some extended functionality relating to Logic Categories and Tags.

Standard filters (no extended functionality):

- All Plugins [26] - Displays all plugins.
- Recently Installed [27] - Filter by plugins installed or updated within the last 7 days.
- Update Available [28] - Filter by plugins that currently have a later version available to download (according to KVR Studio Manager).
- Plugin Type [29] - Filter by plugin type as defined in the audio unit metadata (consolidated to 'FX' and 'Instrument').
- Developers [30] - Filter by developer.

### Logic Categories

This section [31] contains all of the custom (user-defined) categories that currently exist within Logic Plug-In Manager. All of these filters have extended functionality:

- Right-click a category for a context menu, giving you the options to edit the category name or remove all plugins from the category. 
- Double-click a category to edit the category name in an inline text field. 
- While within a category filter, select a plugin in the Plugin Table and hit backspace to remove it from the category. 
- Drag-and-drop a plugin from the Plugin Table onto a category to add it to that category. 
- Add a new Logic Category by clicking the '+' at the bottom of the category list.
- Remove a Logic Category by selecting it and then clicking the '-' at the bottom of the list.

All of the above actions are written directly to Logic (no sync required).

### Tags

This section [32] allows you to filter by tags that have been assigned to plugins in the 'Tags' section of the Detail View. All of these filters have extended functionality:

- Tag filters will be created/removed dynamically (i.e. adding a new tag to a plugin automatically creates a tag filter).
- Right-click a tag filter for a context menu, giving you the option to 'Export to Logic'. Selecting this option exports the selected Tag Category to Logic as a Logic Category (i.e. a new Logic Category is created containing all of the plugins within the tag filter). These changes are written directly to Logic (no sync required).
- While within a tag filter, select a plugin in the Plugin Table and hit backspace to remove it from the Tag Category (this also removes the tag from the plugin in Detail View).
- Drag-and-drop a plugin from the Plugin Table onto the tag filter to add it to the Tag Category (this also adds the tag to the plugin in Detail View).
- Remove a Tag Category by selecting it and then clicking the '-' at the bottom of the list (this also removes the tag from any plugins it is currently assigned to in Detail View).

### I/O Label Manager

This [33] opens Aurora's built-in I/O Label Manager (see I/O Label Manager section).
<br>
<br>
 
## Menu Bar

There are various options available in the Menu Bar to improve workflow. 

- Edit -> Batch Operations: Various self-explanatory batch operations for removing user-defined data such as custom names and tags.
- View -> Switch to Light/Dark Mode: Switch between Dark Mode and (if you insist on burning out your retinas) Light Mode.
- View -> Show/Hide Custom Plugin Names: Exactly the same functionality as the action button of the same name. 
- Sync -> Sync with KVR Studio Manager: Exactly the same functionality as the action button of the same name. 
- Sync -> Refresh Plugins: Exactly the same functionality as the action button of the same name. 
- Export -> Export Tag Groups to Logic: The same functionality as the 'Export to Logic' tag filter context menu function, but in batch. Selecting this will open a dialogue box asking you to select multiple tag groups to export to Logic as Logic Categories. 
- Export -> Export Current List to CSV: Exactly the same functionality as the action button of the same name. 
- Window -> Open I/O Label Manager: Opens Aurora's built-in I/O Label Manager (see I/O Label Manager section).
<br>

## I/O Label Manager

<img width="1236" height="868" alt="Docs4" src="https://github.com/user-attachments/assets/f4e218c9-1c61-49ec-b2ee-a4f76cdf8924" />

This is an extended version of Logic's 'I/O Labels' window. Aurora has various functions designed to make this feature more useful. 

### Action Bar

The action bar consists of the following:

- Import from Logic [34]: This imports the current I/O View settings from Logic. Whenever you make a change in Logic (i.e. you change a channel or bus name), you need to use the Import from Logic function to pull these changes to Aurora. They will not sync automatically, this is by design (see below).
- Export to Logic [35]: This exports the changes made in Aurora's I/O Label Manager to Logic. Changes do not sync automatically, this is by design (see below).

### I/O Preset Manager

Aurora's I/O Label Manager has built in preset manager, allowing for preset save and recall. It also allows for importing and exporting - this may be useful for sharing your I/O presets with others.

- Save as Preset [36] - Saves the currently displayed I/O settings in the preset manager. 
- Select Preset [37] - Select a previously saved/imported preset from the dropdown menu.
- Manage Presets [38] - Import, Export, Rename or Delete your presets.

### Inputs / Outputs / Busses

This [39] switches the I/O Table between displaying Inputs, Outputs and Busses.

To the far right of the window, underneath 'Manage Presets', the audio interfaces that are currently being used by Logic are displayed [40] (this defines the channels being pulled by Aurora). A quick note regarding this: it is recommended that you don't assign 'System Setting' as the Logic input and/or output when using Aurora. It might work fine, but it can be janky.

### I/O Table

If you've used Logic's 'I/O Labels' window, this table should be instantly familiar to you. It functions in exactly the same way:

- Channel [41] - The name of the channel as defined by Logic. 
- Provided by Driver [42] - The name of the channel as defined by the audio device (if the audio device provides a name).
- Long [43] - The long name of the channel as defined by the user. This is inline editable via double click (same as Logic's I/O Labels window).
- Short [44] - The short name of the channel as defined by the user. This is inline editable via double click (same as Logic's I/O Labels window).

Use the radio buttons [45] in each row to select which name (between Channel, Provided by Driver and User) should be used by Logic for each channel. 

Once changes are made to the I/O table (either manually or via loading a preset), the 'Export to Logic' button must be clicked for these changes to be written to Logic. If you navigate away from the I/O Label Manager window without doing this, all changes will be discarded.

The reason automatic pulling from Logic (or writing to Logic) is not implemented for the I/O window is essentially because making unwanted changes to I/O names can be a lot more destructive to a workflow than the other functions Aurora has that sync automatically. This is especially true when working with presets that could easily change dozens/hundreds of bus names at a time. 

Aurora backs up the existing Logic I/O labels before overwriting them with new ones to mitigate for accidental overwrites/loss of data. These backups can be found in Aurora's app storage directory (~/Library/Application Support/Aurora). Restoring directly from backup will be implemented in a future version of Aurora, but for the time being you can simply replace your entire .plist file with this backed up version to restore your I/O settings. Be aware that doing this will also restore ALL of your Logic preferences to the state they were in when backed up. 
<br>
<br>

## Settings (Preferences)

<img width="1012" height="664" alt="Docs5" src="https://github.com/user-attachments/assets/f03e7aae-1e76-4614-bbe6-ef6facc507bc" />

The Settings menu contains several options that allow you to personalize/streamline your experience with Aurora. 

### General

- Hide Sidebar Counters [46] - Hides the numerical counters displayed within the sidebar for each filter. 
- Hide 'Up to Date' and 'Can't Sync' badges [47] - Hides these specific badges. This option is only available when Aurora is synced with KVR Studio Manager.
- Auto-sync with KVR Studio Manager on start [48] - Aurora will scan KVR Studio Manager for any updates to the local database on every launch. This option is only available when Aurora is synced with KVR Studio Manager. 

### External Integrations

This section displays the 'sync' status of the external dependencies Aurora uses to function correctly. 'Logic Preferences' [49] and 'Logic Tags Folder' [50] should always be connected. 'KVR Studio Manager' [51] will only show as connected is KVR Studio Manager is installed on your system (this integration is optional). If any of the dependencies are unlinked/broken, you can fix them using the 'Link' button (The 'Link' button will only display if Aurora detects that an integration is broken).

If you've uninstalled KVR Studio Manager, you can use the 'Unlink' feature [52] to make sure that Aurora doesn't continue to try to sync with it/display the KVR-exclusive features.
