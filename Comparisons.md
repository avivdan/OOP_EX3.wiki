> Our Comparisons\
  The last projects didn't go well so we can see We actually improved our graph algorithms from the run time bar chart

## Dijkstra comparison 
![Dijkstra](https://github.com/avivdan/OOP_EX3/blob/master/pics/ST.png)

## SCC 
![SCC](https://github.com/avivdan/OOP_EX3/blob/master/pics/SCC.png)
> It was the biggest gap comparison because we added an attribute in python called in_edges that get the edges come in.\
  On the one hand it increase graph space complexity O(V+2E) but our [Kosaraju algorithm](https://en.wikipedia.org/wiki/Kosaraju%27s_algorithm) was implemented in our java graph and we did transpose the graph each time for single Strongly Connected Component => O(V+E)^2

## sSCC
![sScc](https://github.com/avivdan/OOP_EX3/blob/master/pics/SCCsingal.png)
> Here we can see that even when transpose in the graph java the gap isn't that big and java is run faster