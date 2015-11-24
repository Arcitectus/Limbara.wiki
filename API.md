**This document describes the functions available for writing scripts.**
Use the following code to obtain a connection to a webbrowser instance:

```c#
IBrowserProcess BrowserProcess = Limbara.App.ReuseOrCreateProcess()?.Result;

IBrowserConnection WebBrowser = Process?.ReuseOrOpenConnection()?.Result;
```

The types below are found in the `Limbara.Interface.RemoteControl` namespace.



## IBrowserProcess
 a browser process can host multiple browsers and has only one address to connect to.
### Config

<table><tr><tr><td>type</td><td>BrowserProcessConfig</td><td>{get;}</td></tr></tr></table>

### ProcessIdFromOS
 id given from operating system.
<table><tr><tr><td>type</td><td>int?</td><td>{get;}</td></tr></tr></table>

### GetBrowsersIds
 requests identifiers of browsers hosted in the process.
<table><tr><tr><td>return type</td><td>IResultOrError&lt;IEnumerable&lt;IBrowserIdMeasurement&gt;&gt;</td><td></td></tr></tr></table>

### OpenConnection
 opening the connection will fail if another connection to the browser is open.
<table><tr><tr><td>return type</td><td>IResultOrError&lt;IBrowserConnection&gt;</td><td></td></tr></tr><tr><tr><td>parameters</td><td colspan="4"><table><tr><td>type</td><td>name</td><tr><td>IBrowserIdMeasurement</td><td>BrowserId</td></tr></table></td></tr></tr></table>

### Connections
 known connections to browsers in this process.
<table><tr><tr><td>type</td><td>IEnumerable&lt;IBrowserConnection&gt;</td><td>{get;}</td></tr></tr></table>

### IsAlive

<table><tr><tr><td>type</td><td>bool</td><td>{get;}</td></tr></tr></table>

### Kill

<table><tr><tr><td>return type</td><td>void</td><td></td></tr></tr></table>


## IBrowserIdMeasurement

### Id

<table><tr><tr><td>type</td><td>string</td><td>{get;}</td></tr></tr></table>

### Type
 The type accessible via the UI seems to be &quot;page&quot;.
<table><tr><tr><td>type</td><td>string</td><td>{get;}</td></tr></tr></table>

### Url
 url at the time of measurement.
<table><tr><tr><td>type</td><td>string</td><td>{get;}</td></tr></tr></table>

### Title
 title at the time of measurement.
<table><tr><tr><td>type</td><td>string</td><td>{get;}</td></tr></tr></table>

### ConnectionOffered
 whether the hosting process has offered to connect to this browser.
<table><tr><tr><td>type</td><td>bool</td><td>{get;}</td></tr></tr></table>

## IBrowserConnection
 Keep in mind that the browser will close the connection when chrome devtools are attached to the browser.
### BrowserId
 A past measurement. changing members such as Url or Title do not reflect the current state.
<table><tr><tr><td>type</td><td>IBrowserIdMeasurement</td><td>{get;}</td></tr></tr></table>

### IsOpen

<table><tr><tr><td>type</td><td>bool</td><td>{get;}</td></tr></tr></table>

### Document

<table><tr><tr><td>type</td><td>IResultOrError&lt;IDocument&gt;</td><td>{get;}</td></tr></tr></table>

### Close
 close the connection, making it easier for others to connect to the browser.
<table><tr><tr><td>return type</td><td>void</td><td></td></tr></tr></table>

### Ping
 returns null if ping was successful.
<table><tr><tr><td>return type</td><td>IError</td><td></td></tr></tr></table>

## IDocument

### locationHref
 The whole URL.<br> Assign to this member to initiate navigation to the passed url.<br> Assigning to this member will eventually result in creation of a new document. This document reference will then not be useful anymore.
<table><tr><tr><td>type</td><td>string</td><td>{set;get;}</td></tr></tr></table>

### locationReload
 starts reloading the resource from the current URL.<br> This will eventually result in creation of a new document. This document reference will then not be useful anymore.
<table><tr><tr><td>return type</td><td>void</td><td></td></tr></tr></table>

### documentElement
 Element which is the root element of the document (for example, the  element for HTML documents).
<table><tr><tr><td>type</td><td>IHTMLElement</td><td>{get;}</td></tr></tr></table>

### GetListElementFromXPath
 Returns the list of elements which match the passed XPath.<br> <a href="https://en.wikipedia.org/wiki/XPath">https://en.wikipedia.org/wiki/XPath</a>
<table><tr><tr><td>return type</td><td>IEnumerable&lt;IHTMLElement&gt;</td><td></td></tr></tr><tr><tr><td>parameters</td><td colspan="4"><table><tr><td>type</td><td>name</td><tr><td>string</td><td>XPath</td></tr></table></td></tr></tr></table>

### GetElementFromXPath
 Returns the first element which matches the passed XPath.<br> <a href="https://en.wikipedia.org/wiki/XPath">https://en.wikipedia.org/wiki/XPath</a>
<table><tr><tr><td>return type</td><td>IHTMLElement</td><td></td></tr></tr><tr><tr><td>parameters</td><td colspan="4"><table><tr><td>type</td><td>name</td><tr><td>string</td><td>XPath</td></tr></table></td></tr></tr></table>

### getElementById
 <a href="https://developer.mozilla.org/en-US/docs/Web/API/Document/getElementById">https://developer.mozilla.org/en-US/docs/Web/API/Document/getElementById</a>
<table><tr><tr><td>return type</td><td>IHTMLElement</td><td></td></tr></tr><tr><tr><td>parameters</td><td colspan="4"><table><tr><td>type</td><td>name</td><tr><td>string</td><td>Id</td></tr></table></td></tr></tr></table>

### readyState
 loading state of the document.<br> <a href="http://www.w3.org/TR/html51/dom.html#dom-document-readystate">http://www.w3.org/TR/html51/dom.html#dom-document-readystate</a>
<table><tr><tr><td>type</td><td>string</td><td>{get;}</td></tr></tr></table>


## IHTMLElement
 Represents any HTML element. HTML elements may implement additional interfaces.
### outerHTML
 Serialized HTML fragment describing the element including its descendants. It can be set to replace the element with nodes parsed from the given string.
<table><tr><tr><td>type</td><td>string</td><td>{set;get;}</td></tr></tr></table>

### innerHTML
 Serialized HTML fragment describing the elements contents including its descendants.
<table><tr><tr><td>type</td><td>string</td><td>{set;get;}</td></tr></tr></table>

### outerText

<table><tr><tr><td>type</td><td>string</td><td>{get;}</td></tr></tr></table>

### innerText

<table><tr><tr><td>type</td><td>string</td><td>{get;}</td></tr></tr></table>

### click
 Sends a mouse click event to the element.
<table><tr><tr><td>return type</td><td>void</td><td></td></tr></tr></table>

### focus
 Makes the element the current keyboard focus.
<table><tr><tr><td>return type</td><td>void</td><td></td></tr></tr></table>

### tagName

<table><tr><tr><td>type</td><td>string</td><td>{get;}</td></tr></tr></table>

### id

<table><tr><tr><td>type</td><td>string</td><td>{set;get;}</td></tr></tr></table>

### setAttribute
 Sets the value of a named attribute of the current node.
<table><tr><tr><td>return type</td><td>void</td><td></td></tr></tr><tr><tr><td>parameters</td><td colspan="4"><table><tr><td>type</td><td>name</td><tr><td>string</td><td>attributeName</td></tr><tr><td>string</td><td>value</td></tr></table></td></tr></tr></table>

### getAttribute
 value of a specified attribute on the element. If the given attribute does not exist, the value returned will either be null or an empty string.
<table><tr><tr><td>return type</td><td>string</td><td></td></tr></tr><tr><tr><td>parameters</td><td colspan="4"><table><tr><td>type</td><td>name</td><tr><td>string</td><td>attributeName</td></tr></table></td></tr></tr></table>

### parentElement

<table><tr><tr><td>type</td><td>IHTMLElement</td><td>{get;}</td></tr></tr></table>

## IHTMLIFrameElement
 provides properties for manipulating the layout and presentation of inline frame elements.
### contentDocument
 The active document in the inline frame&#39;s nested browsing context.
<table><tr><tr><td>type</td><td>IDocument</td><td>{get;}</td></tr></tr></table>

### src
 URL of the embedded page.
<table><tr><tr><td>type</td><td>string</td><td>{set;get;}</td></tr></tr></table>

