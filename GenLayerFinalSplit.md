Biome provider scripts output two genlayers - genlayer1, which is used for things like terrain height generation, and genlayer2, which is used for actual biome placement, and is traditionally just genlayer1 with a voronoizoom applied. GenLayerFinalSplit caches their shared output, potentially halving the performance cost of generating a chunk. It should be placed right before the two genlayers diverge - normally, this is when the voronoizoom is applied to make genlayer2.

~~~
GenLayerExample(whatever...)


GenLayerFinal = new GenLayerFinalSplit(1000, GenLayerExample)
GenLayerVoronoiFinal = new GenLayerVoronoiZoom(1000, GenLayerFinal)

setGenLayers(GenLayerFinal, GenLayerVoronoiFinal)