GenLayerCacheStore and GenLayerCacheRetrieve are a pair meant for use with proxy dimensions (https://github.com/BlueFeuer/CaveGenerator). Essentially, if you have multiple dimensions that share most of their genlayers, you can simple store the shared output, before retrieving it in different dimensions for the final generation stuff.

To properly use this, you first must set up a cachegroup, which is a collection of dimension IDs that will concurrently generate the same chunks in all of the dimensions when one generates in any of them.

Secondly, the shared biome provider script must end with a GenLayerCacheStore, rather than the traditional setGenLayers.