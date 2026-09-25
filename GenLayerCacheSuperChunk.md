If you have a lot of genlayers prior to heavy magnification in your script, you could benefit from superchunk caching! Essentially, while neighboring chunks obviously have different data at the end of generation, after a few zoom layers they share the exact same data, which means if you do heavy calculations (think lots of touching layers or something) prior to at least 5 layers of magnification, you could save performance due to not having to recalculate the shared portion.



==Insert high-resolution desert image or something==
At this resolution level, chunks request distinct information (obviously). Consider the size of the desert biome here, which spans multiple chunks.

==Insert low-resolution desert image here==
But looking at it earlier in generation, the entire desert is only one cell wide! The way magnification layers work means that all those chunks in the first image that generate desert biome reference the same single cell at this resolution level, meaning neighboring chunks all share the exact same data here. Superchunks cache this area after it's generated for the first time, and reuse it for neighboring chunks.

At 4 levels of magnification above the final resolution, a given cell represents a chunk, meaning you must be at least 5 levels of magnification above final resolution to use superchunk caching. Each level of magnification above that increases the total area that will reference the cache, and is indicated by the scale integer in the constructor method. It is up to you as a packmaker to ensure you put the correct number.

You can use multiple superchunk caches at different resolutions, but you must ensure that each one uses a different identifier string, to prevent corruption. The only time multiple superchunk genlayers should share an identifier string is if you use a proxy dimension that shares those genlayers with the main dimension being loaded. In such a case, you should set the proxy dimension genlayer's isSilent boolean to true, when in all other scenarios it should be set to false. Normally, superchunks keep count of how many times the cache has been referenced, and delete themselves when all relevant areas have been generated. Setting isSilent to true will prevent the proxy from "double-dipping". 

You should also only use superchunk genlayers at linear points in the biome provider - do not place them in split areas, such that they may be referenced multiple times per chunk generation. You can use splitcaches below them to allow for branches below them, so long as the actual splitcache layer is placed below them in the biome provider.

Superchunk caching can only function if you've placed a GenLayerFinalSplit at the bottom of your provider script, which is good practice regardless. Absent that genlayer, superchunks will simply not cache anything.