Task spec from Dorothy:

```
Dear Ragav,
 
sorry for my late reply, I’ve been away for a few days of relaxation before the summer.
I’m glad to hear you are interested in building web sites – that will be the backbone of our summer projects,
 
in the short term, I have a little project that has just popped up about saving a patch of bush from the bulldozers. A very common theme in conservation. 
I’m attaching a .kml file that defines the boundary of the affected area. it is in Central NSW, inland from Newcastle, near Mudgee, where a giant coal seam is accessible. It is also a very beautiful area.
are you able to work out which of the Atlasser blocks overlap this area? Ask Dick to check your findings. [Dick the area is to the west of Munghorn Gap Nature Reserve].
if so, can you produce a list of the at-risk (declining populations) small woodland birds your team identified that occur in those blocks.
we can then use that as more evidence for not smashing the bush, by showing that the birds are in the surrounding area too and are already struggling to find a home. Show on the list their diet, foraging & habitat needs, nesting needs. 
The submission is due 10th December.
 
have fun
Cheers
Dorothy
```

## Subtasks 

- [ ] load the .kml file into the python notebook using geopandas   
- [ ] Apply a grid on the region defined by the .kml file. 
    - [ ] 5 minute radius grid same as the atlassers data. 
    - [ ] Overlapping regions can be identified by the center data.
- [ ] set of all birds observed in that region across every year.List of



## Questions: 

1) What is a .kml file? 
kml stands for keyhole markup language. It contains similar to xml files. Basically a bunch of points that form a polygon 

2) How do I process kml files in python? 
Geopandas data frame

3) Applying a grid to the kml data.
The altassers data uses 10 minute blocks. which means that a degree can hold 6 blocks. So I find hte 


## Email body

Hi Dorothy and Dick, 

This document explains my work and findings on the Moorlarben Task that you assigned to me last week. 

I processed the file in python with the help of a library called geopandas. Then I applied a 10 minute grid onto the region just like the format in the Atlassers dataset. 

After finding the overlap with the locations in the atlassers database. I was surprised to find that it only overlapped with one block. 