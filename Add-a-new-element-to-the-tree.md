## Description

You can use the "add()" method of the class to add a new element to the tree:

`mixed add ( integer $parent , string $title , [ integer $position = false] )`

| Type | Name | Description |
| :------------- | :------------- | :------------- |
| integer | $parent | The ID of the parent node. Use "0" to add a topmost node. |
| string | $title | The title of the node. |
| integer | $position | (Optional) The position the node will have among the parent node's children nodes.<br/><br/>When parent node is given as "0", this refers to the position the node will have among the topmost nodes.<br/><br/>The values are 0-based, meaning that if you want the node to be inserted as the first child of the target node, you have to use "0", if you want it to be second, use "1", and so on.<br/><br/>If not given (or given as boolean FALSE), the node will be inserted as the last of the parent node's children nodes. |

**Return:** Returns the ID of the newly inserted node or FALSE on error.

## Example

`// add a new topmost node`<br/>
`$node = $f3p->add(0, 'Main');`

`// add a child node`<br/>
`$f3p->add($node, 'Child 1');`

`// add another child node`<br/>
`$f3p->add($node, 'Child 2');`

`// insert a third child node`<br/>
`// notice the "1" as the last argument, instructing the script to insert the child node`<br/>
`// as the second child node, after "Child 1"`<br/>
`// remember that the trees are 0-based, meaning that the first node in a tree has the index 0!`<br/>
`$f3p->add($node, 'Child 3', 1);`

`// and finally, insert a fourth child node`<br/>
`// notice the "0" as the last argument, instructing the script to insert the child node`<br/>
`// as the very first child node of the parent node`<br/>
`// remember that the trees are 0-based, meaning that the first node in a tree has the index 0!`<br/>
`$f3p->add($node, 'Child 4', 0);`
