## Video Tutorial - From Zero to Hero in Test Automation in 20 minutes!!!
[![Video from zero to hero](http://23.236.144.243/VisualTAFScreenshots/youtubevideo.png)](https://www.youtube.com/watch?v=f3dMvVQ7NpA)


## Interacting with page elements
As you probably know, automated testing boils down to interacting with web page html elements and with Exl.js tool you use following commands

- **click(< obj >, [flag] )**  <br/>
    **Description** <br/>
    Performs click on web page element. <br/>
    **Parameters** <br/>
    obj = page element<br/>
    flag (optional) = makes click data-driven, it's like condition, if flag == *null* or "" (empty string) then no click is performed <br/>
    **Example:**<br/>
        click(newTicketPage.CreateBtn );