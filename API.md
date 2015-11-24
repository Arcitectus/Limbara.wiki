This document describes the functions available for writing scripts.

## IDocument
### locationHref
<table>
<tr><td>type</td><td style="font-family:Courier New">string</td><td>{set; get;}</td></tr>
<tr><td colspan=4">The whole URL.<br>Assign to this member to navigate.</td></tr>
</table>

### GetListElementFromXPath
<table>
<tr><td>type</td><td style="font-family:Courier New">IEnumerable&lt;IHTMLElement&gt;</td></tr>
<tr><td>parameters</td>
<td>
<table style="font-family:Courier New"><tr><td>string</td><td>XPath</td></tr></table>
</td></tr>
<tr><td colspan=4">Returns a list of elements which match the passed XPath.<br><a href="https://en.wikipedia.org/wiki/XPath">https://en.wikipedia.org/wiki/XPath</a></td></tr>
</table>

