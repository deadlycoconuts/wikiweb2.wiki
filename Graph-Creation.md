The application uses the Javascript library [D3.js](https://d3js.org/) to create an interactive [force-directed graph](https://en.wikipedia.org/wiki/Force-directed_graph_drawing). The graph is defined by the list of nodes and edges ```nodeList``` and ```linkList``` that we have derived earlier from [Web Scraping](https://github.com/DeadlyCoconuts/wikiweb2/wiki/Web-Scraping). 

## Table of Contents

- [Creation of Nodes, Labels and Edges](#Creation-of-Nodes,-Labels-and-Edges)
- [Scraping Data off Wikipedia](#scraping-data-off-wikipedia)
- [Processing all those Data](#processing-all-those-data)

## Creation of Nodes, Labels and Edges
To begin with any graph, we would need some nodes, labels and edges (the text that accompany the nodes). This is easily done using the data objects ```nodeList``` and ```linkList``` that we have derived earlier. Note that in ```script.js```, these 2 lists are named as ```nodes``` and ```links```.
### Creating the Nodes
What essentially happens is that a node, in this case represented solely by a circle, will be created for each item (or Wikipedia page) found in ```nodes```. 
```Javascript
nodeElements = nodeGroup 
    .selectAll('circle')
    .data(nodes, node => node.id); // binds circles to nodes created
    
nodeElements.exit().remove(); // selects and removes elements that need to be removed

const nodeEnter = nodeElements 
    .enter()
    .append('circle') // creates circles for nodes without a circle element
    .attr('r', radius)
    .attr('fill', node => getNodeColor(node))
    .attr('stroke', node => d3.rgb(getNodeColor(node)).darker())
    .call(dragDrop)
    .on('click', selectNode);

nodeElements = nodeEnter.merge(nodeElements);
```
Each circle is defined by certain attributes: for example, they all have the same radius but are coloured differently depending on their node level. The source node is always green, whereas the other nodes are by default grey, except when they are being selected, or are neighbours of a selected node:
```Javascript
function getNodeColor(node, neighbors) {
    if (neighbors instanceof Array && neighbors.indexOf(node.id) > -1) {
        return node.level === 0 ? '#e1fb39' : 'orange'
    }
    return node.level === 0 ? '#a6fb39' : 'gray' 
}
```
### Creating the Labels
Similarly, for each node we would like to create a label to describe it. This would preferably be the title of the page that the node represents. Furthermore the position of each label is set to accompany the node that they describe:
```Javascript
textElements = textGroup
    .selectAll('text')
    .data(nodes, node => node.id);
    
textElements.exit().remove();
    
const textEnter = textElements
    .enter()
    .append('text')
    .text(node => node.label)
    .attr('font-size', 7)
    .attr('dx', 15) // defines position of label
    .attr('dy', 4) // defines position of label
    .attr('fill', node => getTextColor(node, []));
    
textElements = textEnter.merge(textElements);
```
Once again, the colour of each label would depend on its node's colour. The function ```getTextColor()``` is used to achieve this:
```Javascript
function getTextColor(node, neighbors) {
    if (node.level == 0) {
        return neighbors.indexOf(node.id) > -1 ? '#e1fb39' : '#a6fb39'
    }
    return neighbors.indexOf(node.id) > -1 ? 'orange' : 'white'
}
```
### Creating the Edges
Last but not least, we need to create edges, each represented by a line, from the ```links``` list to represent the connections between the nodes.
```Javascript
linkElements = linkGroup
    .selectAll('line')
    .data(links, link => {
        return link.target.id + link.source.id
    });
    
linkElements.exit().remove();

const linkEnter = linkElements
    .enter()
    .append('line')
    .attr('stroke-width', 1)
    .attr('stroke', '#E5E5E5');
    
linkElements = linkEnter.merge(linkElements);
```
## Drag and Drop
The 
## Simulation

## 

