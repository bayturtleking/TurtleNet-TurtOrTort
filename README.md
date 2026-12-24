model for turtlenet that is trained off of 48 turtle species with around 200 pictures from iNaturalist per species.
it tells you what type of turtle or tortoise is in the picture


gen 2 models:
* turtortort-g2-58 (tot-g2-58) has 58 species. it has an overall 10% better accuracy score than turtortort58 across all 58 species but is a bit slower.
gen 1 models:
* turtortort58 (tot58) has 58 species, but accuracy may be lower on species already in turtortort48. it also has a few more images for existing species than turtortort48.
* turtortort48 (tot47) has 48 species and has better accuracy for those specific species
gen 0 models:
* turtortort3 (tot3) has 3 classes (tortoise, sea turtle, freshwater turtle). it has barely any training data and gets it wrong a lot. this one was made with google teachable machines


https://turtortort.turtlenet.club
