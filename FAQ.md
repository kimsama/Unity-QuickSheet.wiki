
_**Q: Can I pull data from Google Sheets at runtime?**_ <br>
**A**: No, Unity-Quicksheet is a tool for easy handling of data at edit time. Saying with the technique point of view, all data retrieved from Excel or Google spreadsheet is stored form of an asset file as [ScriptableObject](http://docs.unity3d.com/ScriptReference/ScriptableObject.html) derived class object to make it easy for serializing and deserializing.

Unity's [ScriptableObject](http://docs.unity3d.com/ScriptReference/ScriptableObject.html) is not a one for persistence data which means there is no way to serialize any **runtime** changed data. Unity-Quicksheet is not invented for that purpose. So if the data you have can be changed at runtime and should be persistence, you should consider other thing such as json which is being for that purpose.

On the other hand, there is no reason to get data from Excel at run time on most of cases. Not likely Excel, it may useful to connect and get data at runtime from _Google Drive_ but to keep the same interfaces with Excel, Unity-Quicksheet does not provide that for Google spreadsheet either.

<br>

_**Q: Does it support all platforms?**_ <br>
**A**:Yes, it can run on any platform specified as Unity's build target platform except one restriction, Google spreadsheet on Web Player build target setting. <br>
Google Spreadsheet plugin does not work in the Unity web player’s security sandbox due to the security restriction on Unity side. So you should change the Platform setting to ‘Stand Alone’ or something else such as _‘iOS’_ or _‘Android’_ platform in the _'Build Setting'_ to make it work.

<br>

_**Q: Can I save any changed data from Unity editor back to Excel or Google spreadsheet?**_ <br>
**A**: No, you can. Keep changes on Excel or Google drive and make one way for the data flow is better for error proof. 

<br>

_**Q: Can I get data from Excel file on OSX of Mac machine?**_ <br>
**A**: Yes, it runs on Mac machine without any problems. Keep it mind that save your excel file as '.xls' not as '.xlsx' file on Mac machine otherwise you may get the error, _‘Can’t read content types part!’_

<br>

_**Q: Can I use 'Open Office' instead of Excel?**_  <br>
**A**: Yes, both of them get same result for '.xls' file.


