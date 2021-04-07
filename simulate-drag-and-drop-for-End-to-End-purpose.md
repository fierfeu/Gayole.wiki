 ## File dd4tests.js is only for E2E test purpose
 * to load this file during E2E test use :

>  `await browser.executeScript("const script = document.createElement('script');
>                                script.src = 'dd4tests.js';
>                                document.body.appendChild(script);");`

 * This file contains global function you can use like this :

>  `let data = await browser.executeScript("const data = begindrag(arguments[0]);return data;",unit2move); `

 * where origine is a valid HTMLElement

## Functions

<dl>
<dt><a href="#begindrag">begindrag(el)</a> ⇒ <code>boolean</code> | <code>DataTransfert</code></dt>
<dd><p>function intiating a drag process.</p>
</dd>
<dt><a href="#dragAndDrop">dragAndDrop(el, zone)</a> ⇒ <code>Boolean</code> | <code>DataTransfer</code></dt>
<dd><p>simulate drag And Drop operation</p>
</dd>
<dt><a href="#dragMoveAndStay">dragMoveAndStay(el, zone)</a> ⇒ <code>Boolean</code> | <code>DataTransfer</code></dt>
<dd><p>simulate drag operation on a valid droppable zone</p>
</dd>
</dl>

<a name="begindrag"></a>

## begindrag(el) ⇒ <code>boolean</code> \| <code>DataTransfert</code>
function intiating a drag process.

**Kind**: global function
**Returns**: <code>boolean</code> - if error<code>DataTransfert</code> - object otherwise
**Author**: fierfeu

| Param | Type | Description |
| --- | --- | --- |
| el | <code>HTMLElement</code> | a draggable HTMLElement |

<a name="dragAndDrop"></a>

## dragAndDrop(el, zone) ⇒ <code>Boolean</code> \| <code>DataTransfer</code>
simulate drag And Drop operation

**Kind**: global function
**Returns**: <code>Boolean</code> - if something went wrong<code>DataTransfer</code> - if action is succesfful
**Author**: fierfeu

| Param | Type | Description |
| --- | --- | --- |
| el | <code>HTMLElement</code> | a valid draggable HTMLElement |
| zone | <code>HTMLElement</code> | a valid drop zone HTMLElement |

<a name="dragMoveAndStay"></a>

## dragMoveAndStay(el, zone) ⇒ <code>Boolean</code> \| <code>DataTransfer</code>
simulate drag operation on a valid droppable zone

**Kind**: global function
**Returns**: <code>Boolean</code> - if something went wrong<code>DataTransfer</code> - if action is succesfful
**Author**: fierfeu

| Param | Type | Description |
| --- | --- | --- |
| el | <code>HTMLElement</code> | a valid draggable HTMLElement |
| zone | <code>HTMLElement</code> | a valid drop zone HTMLElement |


### Made with [jsdoc2md](https://github.com/jsdoc2md/jsdoc-to-markdown)