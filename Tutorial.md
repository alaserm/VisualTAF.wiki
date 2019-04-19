## Video Tutorial - From Zero to Hero in Test Automation in 20 minutes!!!
[![Video from zero to hero](http://23.236.144.243/VisualTAFScreenshots/youtubevideo.png)](https://www.youtube.com/watch?v=f3dMvVQ7NpA)


## Interacting with page elements
As you probably know, automated testing boils down to interacting with web page html elements and with Exl.js tool you use following commands

- **click(obj, [flag] )**  <br/>
    **Description** <br/>
    &nbsp;&nbsp; Performs click on web page element. <br/>
    **Parameters:** <br/>
    &nbsp;&nbsp; obj = page element<br/>
       &nbsp;&nbsp; flag (optional) = makes click data-driven, it's like condition, if flag == *null* or "" (empty string) then no click is performed, this command is skipped. If this parameter is omitted then click is always performed. <br/>
    **Example:**<br/>
      &nbsp;&nbsp; *click(newTicketPage.CreateBtn );*

- **typeText(obj, text )**  <br/>
    **Description** <br/>
    &nbsp;&nbsp; Types text in web element.  <br/>
    **Parameters:** <br/>
    &nbsp;&nbsp; obj = page element<br/>
       &nbsp;&nbsp; text = text to type in the element, if text == *null* or "" (empty string) then this command is skipped. <br/>
    **Example:**<br/>
      &nbsp;&nbsp; *typeText(newTicketPage.subject, params.get("subject") );*

