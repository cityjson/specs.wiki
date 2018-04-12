# Compression v0.6

| file     | CityGML size (original) | CityGML size (w/o spaces) [1] | textures | CityJSON [2] | CityJSON compressed [3] | compression [4] |
| -------- | ----------------------- | ------------------------- |--------- | -------- | ------------------- | ----------- |
| [CityGML demo "GeoRes"](https://www.citygml.org/samplefiles/) | 4.3MB | 4.1MB | yes | 582KB | 524KB | 8.0 |
| [CityGML v2 demo "Railway"](https://www.citygml.org/samplefiles/) | 45MB | 34MB | yes | 4.5MB | 4.3MB | 8.1 |
| [Den Haag "tile 01"](https://data.overheid.nl/data/dataset/3d-model-den-haag) | 23MB | 18MB | no, material | 3.1MB | 2.9MB | 6.2 |
| [Montréal VM05](http://donnees.ville.montreal.qc.ca/dataset/maquette-numerique-batiments-citygml-lod2-avec-textures/resource/36047113-aa19-4462-854a-cdcd6281a5af) | 56MB | 42MB | yes | 5.7MB | 5.4MB | 7.8 |
| [New York LoD2 (DA13)](https://www1.nyc.gov/site/doitt/initiatives/3d-building.page) | 590MB | 574MB | no | 110MB | 105MB | 5.5 |
| [Rotterdam Delfshaven](http://rotterdamopendata.nl/dataset/rotterdam-3d-bestanden/resource/edacea54-76ce-41c7-a0cc-2ebe5750ac18) | 16MB | 15MB | yes | 2.8MB | 2.6MB | 5.4 |
| [Vienna (the demo file)](https://www.data.gv.at/katalog/dataset/86d88cae-ad97-4476-bae5-73488a12776d) | 37MB | 36MB | no | 5.6MB | 5.3MB | 6.8 |


1. CityGML files have all the carriage returns, tabs and spaces removed with [this script](https://gist.github.com/hugoledoux/acc66a41b2262ff9b8efb7cf515440f9), for a fair estimation of the compression factor
2. CityJSON do not contain CR or spaces or any formatting, but have coordinates represent as double/float
3. CityJSON compressed means [integer coordinates](http://www.cityjson.org/en/0.6/specs/#transform-object-to-compress-a-cityjson-file)
4. compression = CityGML size (w/o spaces) / CityJSON compressed
5. the file size doesn't take into account the size of the textures files (PNG, JPG, etc) since CityJSON refers to the same ones. It does take into account the space it takes to refer to these