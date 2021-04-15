## Description

You can use the "copy()" method of the class to create a copy of an element (including its descendant elements) as the child element of a given element:

`mixed copy ( integer $source , integer $target , [ integer $position = false] )`

| Type | Name | Description |
| :------------- | :------------- | :------------- |
| integer | $source | The ID of an element to copy.<br><br>__Remember that the element will be copied together with all its descendant elements!__ |
| integer | $target | The ID of an element which will become the copy's parent element.<br><br>Use "0" to make the copy a topmost node. |
| integer | $position | (Optional) The position the element will have among the target elements children elements.<br><br>When target element is "0", this refers to the position the element will have among the topmost elements.<br><br>The values are 0-based, meaning that if you want the element to be inserted as the first child of the target element, you have to use "0", if you want it to be second, use "1", and so on.<br><br>If not given (or given as boolean FALSE), the element will be inserted as the last of the target elements children elements. |

**Return:** Returns the ID of the newly created copy, or FALSE on error.

## Example

`// insert a topmost element`<br>
`$element = $f3t->add(0, 'Main');`<br><br>
 
`// add a child element`<br>
`$child1 = $f3t->add($element, 'Child 1');`<br><br>
 
`// add another child element`<br>
`$child2 = $f3t->add($element, 'Child 2');`<br><br>
 
`// create a copy of "Child 2" element and put it as "Child 1"'s child`<br>
`$f3t->copy($child2, $child1);`
