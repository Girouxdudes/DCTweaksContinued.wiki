Whenever multiple genlayers reference the same parent, the parent must be calculated separately for each child genlayer, which can exponentially increase associated performance costs. GenLayerCacheSplit stores its parent genlayer based on the largest requested child layer and reuses the cache, meaning a potentially infinite number of genlayers can use the same parent, so long as they're properly set up.

GenLayerCacheSplit cannot function alone, it needs a ''resolving'' genlayer beneath it, which must share the same string identifier it uses. GenLayerRecombine, GenLayerCacheStore, and GenLayerZoomSpecial can all resolve a cache store genlayer, but for it to function properly both parent layers need to reference genlayers that are children of the matching cachesplit.

~~~
GenLayerBase = new GenLayerCacheSplit(1000, GenLayerPrior, "splitExample")

GenLayerChildA = new GenLayerTouching(1000, GenLayerBase)

GenLayerChildB = magnify(1000, GenLayerBase, 2)

GenLayerFinal = new GenLayerRecombine(1000, GenLayerChildA, GenLayerChildB, "splitExample")
~~~
While you can nest cachesplits inside other cachesplits, you must resolve the inner split before the outer one! For instance, this example is fine:
~~~
GenLayerBigSplit = new GenLayerCacheSplit(1000, GenLayerPrior, "splitBig")

GenLayerBigChildA = new GenLayerTouching(1000, GenLayerBigSplit)

//this smaller split starts and ends entirely within the larger splitcache
GenLayerBigChildB = new GenLayerCacheSplit(1000, GenLayerBigSplit, "splitSmall")
GenLayerSmallChildA = new GenLayerTouching(1000, GenLayerBigChildB)
GenLayerSmallChildB = new GenLayerTouching(1000, GenLayerBigChildB)
GenLayerSmallRecombine = new GenLayerRecombine(1000, GenLayerSmallChildA, GenLayerSmallChildB, "splitSmall")

GenLayerBigRecombine = new GenLayerRecombine(1000, GenLayerBigChildA, GenLayerSmallRecombine, "splitBig")

