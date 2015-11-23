## Limbara.Interface ##

##### F:Limbara.Interface.BrowserProcessConfig.ChromeExePath

 Path to the executable file. 



---
##### F:Limbara.Interface.BrowserProcessConfig.AddressTcpRangeBoundA

 If the addresses in the range between bound A and bound B are already occupied, connecting to the process will fail. 



---
##### F:Limbara.Interface.BrowserProcessConfig.AddressTcpRangeBoundB

 If the addresses in the range between bound A and bound B are already occupied, connecting to the process will fail. 



---
##### F:Limbara.Interface.BrowserProcessConfig.UserDataDir

 https://www.chromium.org/user-experience/user-data-directory A unique (in the set of currently running processes) user-data-dir should be chosen to create a new process. 



---
##### P:Limbara.Interface.RemoteControl.IBrowserIdMeasurement.Type

 The type accessible via the UI seems to be "page". 



---
##### P:Limbara.Interface.RemoteControl.IBrowserIdMeasurement.Url

 url at the time of measurement. 



---
##### P:Limbara.Interface.RemoteControl.IBrowserIdMeasurement.Title

 title at the time of measurement. 



---
##### P:Limbara.Interface.RemoteControl.IBrowserIdMeasurement.ConnectionOffered

 whether the hosting process has offered to connect to this browser. 



---
# T:Limbara.Interface.RemoteControl.IBrowserConnection

 Keep in mind that the browser will close the connection when chrome devtools are attached to the browser. 



---
##### P:Limbara.Interface.RemoteControl.IBrowserConnection.BrowserId

 A past measurement. changing members such as Url or Title do not reflect the current state. 



---
##### M:Limbara.Interface.RemoteControl.IBrowserConnection.Close

 close the connection, making it easier for others to connect to the browser. 



---
##### M:Limbara.Interface.RemoteControl.IBrowserConnection.Ping

 returns null if ping was successful. 

Returns: 



---
##### P:Limbara.Interface.RemoteControl.IDocument.locationHref

 The whole URL. Assign to this member to navigate. 



---
##### M:Limbara.Interface.RemoteControl.IDocument.locationReload

 reloads the resource from the current URL. 



---
##### M:Limbara.Interface.RemoteControl.IDocument.GetListElementFromXPath(System.String)

 https://en.wikipedia.org/wiki/XPath 

|Name | Description |
|-----|------|
|XPath: ||
Returns: 



---
##### M:Limbara.Interface.RemoteControl.IDocument.GetElementFromXPath(System.String)

 https://en.wikipedia.org/wiki/XPath 

|Name | Description |
|-----|------|
|XPath: ||
Returns: 



---
##### M:Limbara.Interface.RemoteControl.IDocument.getElementById(System.String)

 https://developer.mozilla.org/en-US/docs/Web/API/Document/getElementById 

|Name | Description |
|-----|------|
|Id: ||
Returns: 



---
##### P:Limbara.Interface.RemoteControl.IDocument.readyState

 loading state of the document. 



---
# T:Limbara.Interface.RemoteControl.IHTMLElement

 Represents any HTML element. HTML elements may implement additional interfaces. 



---
##### P:Limbara.Interface.RemoteControl.IHTMLElement.outerHTML

 Serialized HTML fragment describing the element including its descendants. It can be set to replace the element with nodes parsed from the given string. 



---
##### P:Limbara.Interface.RemoteControl.IHTMLElement.innerHTML

 Serialized HTML fragment describing the elements contents including its descendants. 



---
##### M:Limbara.Interface.RemoteControl.IHTMLElement.click

 Sends a mouse click event to the element. 



---
##### M:Limbara.Interface.RemoteControl.IHTMLElement.focus

 Makes the element the current keyboard focus. 



---
##### M:Limbara.Interface.RemoteControl.IHTMLElement.setAttribute(System.String,System.String)

 Sets the value of a named attribute of the current node. 

|Name | Description |
|-----|------|
|attributeName: ||
|Name | Description |
|-----|------|
|value: ||


---
##### M:Limbara.Interface.RemoteControl.IHTMLElement.getAttribute(System.String)

 value of a specified attribute on the element. If the given attribute does not exist, the value returned will either be null or an empty string. 

|Name | Description |
|-----|------|
|attributeName: ||
Returns: 



---
# T:Limbara.Interface.RemoteControl.IHTMLIFrameElement

 provides properties for manipulating the layout and presentation of inline frame elements. 



---
##### P:Limbara.Interface.RemoteControl.IHTMLIFrameElement.contentDocument

 The active document in the inline frame's nested browsing context. 



---
##### P:Limbara.Interface.RemoteControl.IHTMLIFrameElement.src

 URL of the embedded page. 



---
# T:Limbara.Interface.RemoteControl.IBrowserProcess

 a browser process can host multiple browsers and has only one address to connect to. 



---
##### P:Limbara.Interface.RemoteControl.IBrowserProcess.ProcessIdFromOS

 id given from operating system. 



---
##### M:Limbara.Interface.RemoteControl.IBrowserProcess.GetBrowsersIds

 requests identifiers of browsers hosted in the process. 

Returns: 



---
##### M:Limbara.Interface.RemoteControl.IBrowserProcess.OpenConnection(Limbara.Interface.RemoteControl.IBrowserIdMeasurement)

 opening the connection will fail if another connection to the browser is open. 

|Name | Description |
|-----|------|
|BrowserId: ||
Returns: 



---
##### P:Limbara.Interface.RemoteControl.IBrowserProcess.Connections

 known connections to browsers in this process. 



---


