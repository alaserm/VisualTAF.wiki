## Video Tutorial - From Zero to Hero in Test Automation in 20 minutes!!!
[![Video from zero to hero](http://23.236.144.243/VisualTAFScreenshots/youtubevideo.png)](https://www.youtube.com/watch?v=f3dMvVQ7NpA)


## Interacting with page elements

- **click(obj, [flag] )**  <br/>
    *Description:* <br/>
    &nbsp;&nbsp; Performs click on web page element. <br/>
    *Parameters:* <br/>
    &nbsp;&nbsp; obj = page element<br/>
       &nbsp;&nbsp; flag (optional) = makes click data-driven, it's like condition, if flag == *null* or "" (empty string) then no click is performed, this command is skipped. If this parameter is omitted then click is always performed. <br/>
    *Example:*<br/>
      &nbsp;&nbsp; click(newTicketPage.CreateBtn );

- **typeText(obj, text )**  <br/>
   *Description:* <br/>
    &nbsp;&nbsp; Types text in web element. <br/>
    *Parameters:* <br/>
    &nbsp;&nbsp; obj = page element<br/>
       &nbsp;&nbsp; text = text to type in the element, if text == *null* or "" (empty string) then this command is skipped. <br/>
    *Example:*<br/>
      &nbsp;&nbsp; typeText(newTicketPage.subject, params.get("subject") );

- **select(list, itemText )**  <br/>
   *Description:* <br/>
    &nbsp;&nbsp; Selects item in a list. <br/>
    *Parameters:* <br/>
    &nbsp;&nbsp; list = page element representing selectable list<br/>
       &nbsp;&nbsp; itemText = text of item that will be selected in the list, if itemText == *null* or "" (empty string) then this command is skipped. <br/>
    *Example:*<br/>
      &nbsp;&nbsp; select(newTicketPage.colorDropdown, "Blue" );

## Verifying page elements (a.k.a checkpoints)

- **assertObjectVisible(obj)**  <br/>
    *Description:* <br/>
    &nbsp;&nbsp; Checks if object is present on the page and is visible. If not then it throws exception that will be shown in report.<br/>
    *Parameters:* <br/>
    &nbsp;&nbsp; obj = page element to be checked<br/>
    *Example:*<br/>
      &nbsp;&nbsp; assertObjectVisible(newTicketPage.createBtn );

- **assertObjectText(obj, text)**  <br/>
    *Description:* <br/>
    &nbsp;&nbsp; Checks if the object has specified text. If not then it throws exception that will be shown in report.<br/>
    *Parameters:* <br/>
    &nbsp;&nbsp; obj = page element to be checked<br/>
    &nbsp;&nbsp; text = Text to be checked. Text can contain prefix "fullmatch/" for exact match and "regexp/" for regexp type of comparison.<br/>
    *Example:*<br/>
      &nbsp;&nbsp; assertObjectVisible(newTicketPage.errorInSubject, params.get("errorInSubject") ); <br/>
      &nbsp;&nbsp; assertObjectVisible(newTicketPage.successMessage, "regexp/Success, your reference \d+" );

- **assertObjectAttrubute(obj, attrName, attrValue)**  <br/>
    *Description:* <br/>
    &nbsp;&nbsp; Checks if the object attribute equals to certain value. If not then it throws exception that will be shown in report.<br/>
    *Parameters:* <br/>
    &nbsp;&nbsp; obj = page element to be checked<br/>
    &nbsp;&nbsp; attrName = Attribute name that you want to check.<br/>
    &nbsp;&nbsp; attrValue = Value that you want to check in object attribute.<br/>
    *Example:*<br/>
      &nbsp;&nbsp; assertObjectAttribute(newTicketPage.subject, "class", "form-element" ); <br/>
      &nbsp;&nbsp; assertObjectAttribute(newTicketPage.description, "cols", params.get("descriptionCols") );

- **assertObjectCss(obj, cssName, cssValue)**  <br/>
    *Description:* <br/>
    &nbsp;&nbsp; Checks if the object css property equals to certain value. If not then it throws exception that will be shown in report.<br/>
    *Parameters:* <br/>
    &nbsp;&nbsp; obj = page element to be checked<br/>
    &nbsp;&nbsp; cssName = Name of css property that you want to check.<br/>
    &nbsp;&nbsp; attrValue = Value of css property.<br/>
    *Example:*<br/>
      &nbsp;&nbsp; assertObjectCss(newTicketPage.errorInSubject, "color", "rgb(169, 68, 66)" ); <br/>

## Waiting for full page load (Ajax, JQuery, Angular, SPA)

- **waitForAngularJQueryJS([timeoutSecs])**  <br/>
    *Description:* <br/>
    &nbsp;&nbsp; Waits until JS/jQuery/Angular calls gets idle before proceeding, this makes sure that page is fully loaded from API. If timeout expires then this function will throw timeout exception.<br/>
    *Parameters:* <br/>
    &nbsp;&nbsp; timeoutSecs (optional) = timeout in seconds to wait until JS/jQuery/Angular calls get idle. Default is 20 seconds.<br/>
    *Example:*<br/>
      &nbsp;&nbsp; waitForAngularJQueryJS();

- **waitForObjectToBecomeInvisible(obj, [timeoutSecs])**  <br/>
    *Description:* <br/>
    &nbsp;&nbsp; Waits until object becomes invisible. It is particularly useful when application shows "spinner" object during loading and hides it when fully loaded. If timeout expires then this function will throw timeout exception.<br/>
    *Parameters:* <br/>
    &nbsp;&nbsp; obj = Object to wait on, until it becomes invisible.<br/>
    &nbsp;&nbsp; timeoutSecs (optional) = timeout in seconds to wait until object becomes invisible. Default is 20 seconds.<br/>
    *Example:*<br/>
      &nbsp;&nbsp; waitForObjectToBecomeInvisible(newTicketPage.loadSpinner, 15);

- **waitForObjectToBecomeVisible(obj, [timeoutSecs] )**  <br/>
    *Description:* <br/>
    &nbsp;&nbsp; Waits until object becomes Visible/Displayed. It is particularly useful when application shows some object when page is fully loaded, e.g. "Proceed" button is hidden first, but when page is fully loaded it becomes visible. If timeout expires then this function will throw timeout exception.<br/>
    *Parameters:* <br/>
    &nbsp;&nbsp; obj = Object to wait on, until it becomes Displayed/Visible.<br/>
    &nbsp;&nbsp; timeoutSecs (optional) = timeout in seconds to wait until object becomes visible. Default is 20 seconds.<br/>
    *Example:*<br/>
      &nbsp;&nbsp; waitForObjectToBecomeVisible(newTicketPage.proceedButton, 15);

- **waitForObjectText(obj, text, timeoutSecs )**  <br/>
    *Description:* <br/>
    &nbsp;&nbsp; Waits until object text becomes equal to certain value. If timeout expires then this function will throw timeout exception.<br/>
    *Parameters:* <br/>
    &nbsp;&nbsp; obj = Object which text we wait on.<br/>
    &nbsp;&nbsp; text = Text to wait on.<br/>
    &nbsp;&nbsp; timeoutSecs (optional) = timeout in seconds to wait until object text becomes equal to certain value. Default is 20 seconds.<br/>
    *Example:*<br/>
      &nbsp;&nbsp; waitForObjectText(newTicketPage.statusLine, "Completed" );

## More self-explanatory helper functions
```javascript
navigate(urlString)

isObjectPresent(obj)
isObjectVisible(obj)
isObjectEnabled(obj)

clearText(obj) 

getText(obj)
getValue(obj)
getAttribute(obj, attrName)
getCssValue(obj, valName)

assertCurrentPageUrl(url)
assertObjectPresent(obj)
assertObjectVisible(obj)

getAlertText()
acceptAlert()
dismissAlert()
```
## Typical Page Object that encapsulates web elements of certain page (stored under "Page Objects" folder in ExlJS tool)
```javascript
//loginPage.js
//Encapsulates web elements of loginPage
var loginPage =
{
	email : selectorAndDescription("#email", "Email Field"), 
	password : selectorAndDescription("#password", "Password Field"), 
	loginButton : selectorAndDescription("button[type=submit]", "Login Button"), 


	url : "http://23.236.144.243/TicketsAUT/public/login"
 };
```

## Typical "form-filling" type of keyword (stored under "Keywords" folder in ExlJS tool)
```javascript
//loginModule.js
//encapsulates all actions related to loginModule

var loginModule = {};
loginModule.login = function(params) {

	navigate(loginPage.url);

	typeText(loginPage.email, params.get('email') );
	typeText(loginPage.password, params.get('password') );
	
	click(loginPage.loginButton );


}
```

*For technical support and questions contact **alaserm@yahoo.com**<br>
I can also provide affordable turn-key automation services for your organisation.*
