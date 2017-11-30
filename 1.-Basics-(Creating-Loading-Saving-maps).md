## to create a new blank map

`
Cs2dMap cs2dMap = new Cs2dMap();
`

## to load an already existsing map
`
Cs2dMap cs2dMap = Cs2dMapReader.read(new File("maps/de_dust.map"));
`

## to save a map
`
Cs2dMapWriter.write(cs2dMap, new File("maps/myNewMap.map"));
`