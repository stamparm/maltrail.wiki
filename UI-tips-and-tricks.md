## 1. Auto-refresh for Maltrail web-page

Users can define auto-refresh period for Maltrail web-page by adding ```/?refresh=N``` in the address line of the browser, where N in seconds. By default, no auto-refresh is given.

For example, ```/?refresh=30``` is given and Maltrail web-page will be automatically refreshed every 30 seconds:

![](https://user-images.githubusercontent.com/7167300/109405457-55a7dc00-7979-11eb-980a-9c62f9a62cb8.png)

## 2. Table page change with keyboard

By pressing left or right keys on the keyboard, users can easily switch from one table page to another, without a need to use the mouse.

## 3. Tags

_Summary_: Tags mechanism allows users to define specific notes for trails to build personal filters on various detection recognition.

### 3.1. Creation

_Preambule_: When creating a tag or set of tags, one should remember, that Maltrail tag mechanism supports Latin alphabet symbols and ```_``` sign only. Symbols of other alphabets and math-signs are ignored.

- To create a new tag or set of tags, do:

1) In Maltrail GUI move the mouse to ```tags``` column.
2) Press left-mouse button inside a desired cell.
3) Write the text you need.
4) Finish tag creation by pressing Enter or by clicking somewhere else on the page.

- To create a set of tags, do 1)-4) by a number of tags you need for the current trail: 

![](https://user-images.githubusercontent.com/7167300/109404506-723f1680-796f-11eb-94ca-853105f388e0.jpg)

### 3.2. Deletion

To delete a target tag, move the mouse on it and press middle-mouse button/mouse-wheel.

### 3.3. Modification

Tag can only be deleted or created.

### 3.4. Filtering

User can filter Maltrail detection list with one or several tags by clicking on the respective tag in series:

![](https://user-images.githubusercontent.com/7167300/109404270-1bd0d880-796d-11eb-92e1-dffec9d1876b.jpg)

Here the user has clicked in series ```tag1```, ```tag2```, and ```tag_3``` respectively to build a relevant filter for Maltrail detection list.

## 4. Report false positive detection

In case, if you sure, that Matrail does a false positive detection, you can inform Matrail developers in several ways:

1) By putting an [Issue](https://github.com/stamparm/maltrail/issues) with a brief description of why Maltrail detection incorrect is.
2) By putting a [Pull request](https://github.com/stamparm/maltrail/pulls) with patch and a brief description why Maltrail detection incorrect is.
3) In Maltrail GUI right-mouse click on a respective detection line and choosing "Report false positive" option. Details will be sent to Maltrail developers for additional analysis.

![](https://user-images.githubusercontent.com/7167300/109492815-33ef4780-7a94-11eb-8dd6-390964a552cb.png)

## 5. Hide specific threat

In case, if you want to hide some threat in Maltrail detection list, do right-mouse click on a respective detection line and choose "Hide threat" option.

![](https://user-images.githubusercontent.com/7167300/109492451-b1ff1e80-7a93-11eb-8c1e-ae667399d408.png)

To revert hidings, one should do **Tools** -> **Flush local storage** algorithm:

![](https://user-images.githubusercontent.com/7167300/111150334-a254ff00-8596-11eb-88ca-4781c8cf218e.png)