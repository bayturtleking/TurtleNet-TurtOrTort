model for turtlenet that is trained off of 48 turtle species with around 200 pictures from iNaturalist per species.
it tells you what type of turtle or tortoise is in the picture


models:
* turtortort58 (tot58) has 58 species, but accuracy may be lower on species already in turtortort48. it may also have a few more images for existing species than turtortort48.
* turtortort48 (tot47) has 48 species and has better accuracy for those specific species

other stuff:
* im currently working on a version of turtortort58 that uses a better starting model and higher in memory res for the images so it should perform better. i also increased the images per species from 400 to 600

https://turtortort.turtlenet.club
