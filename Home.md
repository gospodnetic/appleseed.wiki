# Google Summer of Code 2017
# Weekly Report on Many-light Sampling Method
Goal of the project is to integrate the new many-light sampling algorithm proposed by Nathan Veghdal

1. [May 15<sup>th</sup> - May 30<sup>th</sup> (Community Bonding Period)](https://github.com/gospodnetic/appleseed/wiki/May-15th---May-30th-(Community-Bonding-Period))

2. [May 31<sup>st</sup> – June 2<sup>nd</sup>](https://github.com/gospodnetic/appleseed/wiki/May-31st-%E2%80%93-June-2nd)

3. [June 5<sup>th</sup> - June 9<sup>th</sup>](https://github.com/gospodnetic/appleseed/wiki/June-5th---June-9th)

## June 12<sup>st</sup> – June 16<sup>th</sup>
* Extend existing `Node` from `bvh_node.h` with `LightTreeNode` template class
    - Allow node expansion by different parameters
    - Currently expanded with `m_node_energy`
* Implementation of `update_nodes_energy()` and `update_energy()` - recursive update of total light energy for each node
* LightTree traversal using `LightTree::sample()` function
    - function returns index of the closest light
    - currently it is an index of light in `m_light_sources` and it corresponds to the `m_non_physical_lights` only because it is the only light source type used - **should be fixed!**
    - light probability is hard coded at the moment
* constructed a test scene containing one point light
* `sample()` tested for the test scene containing one point light - works, yaaay

![CDF sample](http://imgur.com/lp8qNGu.png)

CDF sample

![LightTree sample](http://imgur.com/olceOwv.png)

LightTree sample

* added `ShadingPoint` to `LightSampler`
    - overloaded `sample()` and `sample_non_physical_lights()` so that they can be used with or without shading point info
    - pass shading point info from the `DirectLightingIntegrator` to the `LightSampler`
* tested `LightTree::sample()` for two point lights placed at opposite sides along the z-axis

![CDF sample](http://imgur.com/rHyWcSo.png)

CDF sample

![LightTree sample](http://i.imgur.com/7r6noKh.png)

LightTree sample

* Added probability
    - weight function is the inverse squared distance falloff
    - node with higher probability is chosen to be traversed
    - still missing Nathan-s `n` variable introducing randomness
    - result (underneath) seems to be a bit brighter on the right of the box, but **still biased**

![LightTree with probability](http://i.imgur.com/zJ3vZIv.png)

LightTree with probability

* Introduced `random_criteria` when choosing lights (Nathan's `n` variable)
    - produced very similar results to CDF sampling
    - still more variance in the image than from CDF sampling
    - **no longer biased**

![LightTree with random criteria](http://i.imgur.com/vTx1xRA.png) 

LightTree with random criteria

* Replaced inverse squared distance falloff with inverse surface area with bbox evaluated as a sphere
    - matches CDF sampling for two lights

![LightTree inverse surface area](http://i.imgur.com/ewd861h.png)

LightTree inverse surface area

![LightTree sample noise free](http://i.imgur.com/KuZJgyK.png)

LightTree sample noise free

![CDF sample noise free](http://i.imgur.com/NbPSDlR.png)

CDF sample noise free

* Removed recursive tree traversal and used iteration
* Tested `LightTree::sample()` on more than two lights
    - occurrence of fireflies
    - one light is completely ignored

![CDF sample](http://i.imgur.com/UBKMJIT.png) 

CDF sample

![LightTree sample](http://i.imgur.com/Tyubs7G.png)

LightTree sample

* `LightTree::sample()` on more than two lights
    - One of the problems could be the faulty partitioner
    - Found out that the `MiddlePartitioner` is actually not working correctly and produces unbalanced tree

### Currently working on:

* unit tests for `MiddlePartitioner`
* fixing `MiddlePartitioner`
* testing for more than one light
    - fix fireflies
* proper light indexing