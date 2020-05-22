### Document Object Model

DOM is a representation of an HTML document. You can see HTML as a nested set of boxes. For each box, there is an object, which we can interact with to find out things as what HTML tag it represents and which boxes and text it contains. 

### Finding elements

If you want a specific node in the document you can do it with `document.body.getElementsByTagName("tagname")`, this collects all elements with the given tag name that are descendants of that node and returns them as an array-like object. You can use `document.getElementById("idname")` to find a specific single node. A third method is `document.getElementsByClassName("classname")`, it retrieves all elements that have the given string in their class attributes

### Changing the document

The shape of the document tree can be modified by changing parent-child relationships. Nodes have a `remove` method to remove them from their current parent node. To add a child node to an element node, we can use `appendChild`, which puts it at the end of the list of children, or `insertBefore`, which inserts the node given as the first argument before the node given as the second argument.

### Creating nodes

Text nodes are created with the `document.createTextNode` method. 

To create element nodes, you can use the `document.createElement` method. This method takes a tag name and returns a new empty node of the given type.

### Attributes

HTML allows you to set any attribute you want on nodes. If you make up your own attribute names, such attributes will not be present as properties on the element's node. You have to use the `getAttribute` and `setAttribute` methods.

To prefix the names of the made-up attributes use `data-` to ensure they do not conflict with any other attributes.