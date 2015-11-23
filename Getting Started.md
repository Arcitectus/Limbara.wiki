# Getting started

## configuration
### path to the browser executable file 'chrome.exe'
In case chrome was installed with the default installer from google, the path to the chrome.exe file will be automatically detected by the application. If that is not the case, enter the path in the tab "Browser"->"config" under "path to chrome.exe".

![configuration](/image/browser.config.png)

### TCP Address to use for remote control
The application connects to the browser via TCP which means that a free TCP address has to be chosen. In most cases  the default value will work. In case it does not, the application will show a message stating "failed to connect to http://127.0.0.1:xxxx" in the log.

### saving the configuration
The current configuration can be saved by clicking the button "write to file" in the tab "Config". It will then be  loaded again when the application starts.

## writing scripts

![script editor](/image/editor.completion.png)

![script log](/image/script.run.succeed.crop.png)

```c#
var Process = Limbara.App.ReuseOrCreateProcess()?.Result;

var Connection = Process?.ReuseOrOpenConnection()?.Result;

Connection.Document.Result.locationHref = "http://duckduckgo.com";

Host.Log("waiting for website to load.");
Host.Delay(4444);

var SearchBox = Connection.Document?.Result?.GetElementFromXPath("//input[@type='text']");

Host.Log("search box found, entering search term.");
SearchBox.setAttribute("value", "Limbara");

var SubmitButton = Connection.Document?.Result?.GetElementFromXPath("//input[@type='submit']");

Host.Log("submit button found, clicking.");
SubmitButton.click();
```