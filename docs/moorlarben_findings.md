Hi Dorothy and Dick, 

This document explains my work and findings on the Moorlarben Task that you assigned to me last week. 

I processed the file in python with the help of a library called geopandas. Then I applied a 10 minute grid onto the region just like the format in the Atlassers dataset. 

After finding the overlap with the locations in the atlassers database. I was surprised to find that it only overlapped with one block ``Cooyal (Munghorn Gap NR west)``. 

![Overlap of the Moolarben lease with the Atlas blocks](../notebooks/outputs/moolarben_block_overlap.png) 

Using the observations data up till DES, There were 3,227 surveys done in this block and 218 species have been observed of which 17 species have "Woodland" as their primary habitat. Going by the ALA IUCN classification, only one of these species is at-risk,  The **Southern Whiteface** (Vulnerable). However, the data tells that it was last observed only in 1999 for a total of 64 times. 

This is the data of the **Southern Whiteface** from my code:

| Common name | Scientific name | ALA IUCN | Surveys | First year | Last year | Sources | Primary diet | Diet breadth | Foraging | Primary habitat | Habitat breadth | Nest type | Nest substrate |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Southern Whiteface | *Aphelocephala leucopsis* | VU | 64 | 1967 | 1999 | Atlas | Invertebrate | 3 | On ground | Woodland | 3 | Dome/Oven | Tree |

and the other species I found in the block. 

| Common name | Scientific name | ALA IUCN | Surveys | First year | Last year | Sources | Primary diet | Diet breadth | Foraging | Primary habitat | Habitat breadth | Nest type | Nest substrate |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Yellow-rumped Thornbill | *Acanthiza chrysorrhoa* | LC | 437 | 1969 | 2021 | Atlas, DES | Invertebrate | 2 | On ground | Woodland | 2 | Dome/Oven | Nest, Shrub/Bush/Vine, Tree |
| White-browed Woodswallow | *Artamus superciliosus* | LC | 202 | 1967 | 2002 | Atlas | Invertebrate | 2 | Understorey | Woodland | 1 | Half Cup/Shallow | Stump, Pole, Tree |
| Red-browed Finch | *Neochmia temporalis* | LC | 113 | 1952 | 2021 | Atlas, DES | Seed | 2 | On ground | Woodland | 3 | Pendant/Bag/Purse | Shrub/Bush/Vine |
| Dusky Woodswallow | *Artamus cyanopterus* | LC | 111 | 1952 | 2008 | Atlas | Invertebrate | 4 | In air | Woodland | 2 | Half Cup/Shallow | Pole, Shrub/Bush/Vine, Tree |
| Restless Flycatcher | *Myiagra inquieta* | LC | 85 | 1952 | 2004 | Atlas | Invertebrate | 1 | Canopy | Woodland | 1 | Cup/Bowl |  |
| Little Lorikeet | *Glossopsitta pusilla* | LC | 75 | 1952 | 2012 | Atlas | Nectar | 3 | Mid height | Woodland | 2 | Cavity (Tree) | Tree |
| Sacred Kingfisher | *Todiramphus sanctus* | LC | 65 | 1952 | 2009 | Atlas | Invertebrate | 3 | On ground | Woodland | 7 | Burrow, Cavity (Tree) | Building, Ground, Nest, Tree |
| Southern Whiteface | *Aphelocephala leucopsis* | VU | 64 | 1967 | 1999 | Atlas | Invertebrate | 3 | On ground | Woodland | 3 | Dome/Oven | Tree |
| Speckled Warbler | *Pyrrholaemus sagittatus* | LC | 54 | 1976 | 2012 | Atlas | Invertebrate | 2 | On ground | Woodland | 4 | Dome/Oven | Ground, Grass |
| Crested Shrike-tit | *Falcunculus frontatus* | LC | 51 | 1952 | 2003 | Atlas | Invertebrate | 3 | Mid height | Woodland | 3 | Cup/Bowl | Tree |
| White-throated Gerygone | *Gerygone olivacea* | LC | 43 | 1968 | 2006 | Atlas | Invertebrate | 1 | Canopy | Woodland | 3 | Pendant/Bag/Purse | Shrub/Bush/Vine, Tree |
| Weebill | *Smicrornis brevirostris* | LC | 28 | 1952 | 2012 | Atlas | Invertebrate | 2 | Canopy | Woodland | 2 | Pendant/Bag/Purse | Tree |
| Horsfield's Bronze-Cuckoo | *Chalcites basalis* | LC | 24 | 1952 | 2001 | Atlas | Invertebrate | 1 | Mid height | Woodland | 3 | No Nest |  |
| Painted Honeyeater | *Grantiella picta* | LC | 15 | 1981 | 1997 | Atlas | Herbivore | 3 | Canopy | Woodland | 4 | Cup/Bowl | Tree |
| Australian Owlet-nightjar | *Aegotheles cristatus* | LC | 11 | 1979 | 2005 | Atlas | Invertebrate | 1 | On ground | Woodland | 4 | Cavity (Tree), No Nest | Building, Stump, Pole, Tree |
| Masked Woodswallow | *Artamus personatus* | LC | 6 | 1977 | 1986 | Atlas | Invertebrate | 2 | Understorey | Woodland | 2 | Cup/Bowl | Stump, Shrub/Bush/Vine, Tree |
| Western Gerygone | *Gerygone fusca* | LC | 3 | 1980 | 1994 | Atlas | Invertebrate | 1 | Understorey | Woodland | 3 | Pendant/Bag/Purse | Shrub/Bush/Vine, Tree |

I haven't able to find the reporting rate trends of these species but I'll be meeting with Stephen tomorrow so i'll share this list with him to find out the reporting rates .    

This task took me a total of 3 hours to complete from initial setup, research and code. Apart from the reporting rates, please let me know if anything is amiss, I am happy to do more work.

Kind regards,  
Ragav Srinivasan
