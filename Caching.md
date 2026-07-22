The way that biome provider scripts are written and then way the game interprets them are completely opposite to on another, which can throw some people off when designing their scripts. What I mean by this is that as packmakers we start with the first layer - something like GenLayerBaseSingle or GenLayerHeatToX or Z, and then write more genlayers beneath them that reference these original layers. As such, it is natural to envision the actual order of biome generation to function in a similar manner, when in fact it works in exactly the opposite direction.

Minecraft takes the final genlayer in a script and works its way backwards through them until it runs out of parent genlayers to check. Crucially, this means that any genlayer that takes two parents, like GenLayerCombine, will run through the entirety of both parents' genlayer tree independently, even if both parents share a parent far back in the script. This means that, if you're recombining genlayers in your script, you effectively double the number of times the game has to calculate those shared parent genlayers, which might not be obvious to the average person. Consider the following:

<img width="446" height="443" alt="chart1" src="https://github.com/user-attachments/assets/2f0c7e60-8d54-47fa-ae7d-c7d31587ade2" />

GenLayerC is the parent genlayer to both D and E, which go on to both serve as parents for GenLayerF. The way this is written in the biome provider script would potentially make you believe that the order of generation goes A -> B -> C -> D & E -> F. In reality, the game understands it more as something like:
<img width="444" height="440" alt="chart2" src="https://github.com/user-attachments/assets/1d55d3ac-3894-4819-9da6-7e685f62ed0f" />

This effectively doubles the number of times genlayers A-C are called, which can quickly ramp up performance costs on longer scripts. This is what GenLayerCacheSplit was designed to solve. Looking at this diagram:

<img width="446" height="523" alt="image" src="https://github.com/user-attachments/assets/f49a6b26-a267-404d-811e-c2d3e17ac7d6" />

GenLayerCacheSplit preemptively calculates the requested areas of all relevant branches and requests the largest area necessary from its parent genlayers, which it then caches for subsequent requests. It needs to be paired with one of three genlayers - GenLayerCacheStore, GenLayerRecombine, or GenLayerZoomFilter, which will trigger the preemptive searching necessary for the cache to function.
