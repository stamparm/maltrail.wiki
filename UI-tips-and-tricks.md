## 1. Auto-refresh for Maltrail web-page

Users can define auto-refresh period for Maltrail web-page by adding ```/?refresh=N``` in the address line of the browser, where N in seconds. By default, no auto-refresh is given.

For example, ```/?refresh=30``` is given and Maltrail web-page will be automatically refreshed every 30 seconds:

![](https://user-images.githubusercontent.com/7167300/109405457-55a7dc00-7979-11eb-980a-9c62f9a62cb8.png)

## 2. Table page change with keyboard

By pressing left or right keys on the keyboard, users can easily switch from one table page to another, without a need to use the mouse. Up and down select a row and Enter opens it. Press `?` for the list of all shortcuts.

## 3. Tags

_Summary_: Tags mechanism allows users to define specific notes for trails to build personal filters on various threats.

### 3.1. Creation

_Note_: When creating a tag or set of tags, use alphanumeric characters.

1) In Maltrail GUI move the mouse to a row and press ```+tag```, or open the threat and use **Tags & note**.
2) Write the tag and press Enter.

Repeat it for as many tags as you need.

### 3.2. Deletion

Press the small cross on the tag.

### 3.3. Modification

Tags can only be deleted or created.

### 3.4. Filtering

User can filter Maltrail detection list with one or several tags by clicking on the respective tag in series:

![](https://user-images.githubusercontent.com/7167300/109404270-1bd0d880-796d-11eb-92e1-dffec9d1876b.jpg)

In this example, has clicked in series ```tag1```, ```tag2```, and ```tag_3``` respectively to build a relevant filter for Maltrail detection list.

## 4. Report false positive detection

To report false positive detection to developers one can do in several ways:

1) By creating an [Issue](https://github.com/stamparm/maltrail/issues) with a brief description of why Maltrail detection incorrect is.
2) By creating a [Pull request](https://github.com/stamparm/trails/pulls) with patch and a brief description why Maltrail detection incorrect is.

A false positive can also be marked as such for yourself: do right-mouse click on the line and choose `False positive`. `Whitelist trail` in the same menu hides it from now on.

## 5. Hide specific threat

In case, if you want to hide a threat from the detection list, do right-mouse click on a respective line and choose `Hide this threat` option.

The line above the table then says how many threats are hidden. Press **show** there to see them, or **clear** to revert all hidings.

## 6. Find out who else contacted it

Open a threat. **Devices that contacted it** lists every device that contacted the same name or address, with the first and the last time, also from before it was listed (Maltrail 4.0).

**Retro-hunt** (or the `h` key) answers the same for any domain or address, and searches all logged days for it.

## 7. Check that detection works

Press **Test detection** in the **Sensors** window of the menu (Maltrail 4.0). It asks for a harmless name that is on the list of trails and waits for its event.
