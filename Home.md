# Google Summer of Code 2017
# Weekly Report on Many-light Sampling Method
Goal of the project is to integrate the new many-light sampling algorithm proposed by Nathan Veghdal

[May 15<sup>th</sup> - May 30<sup>th</sup> (Community Bonding Period)](https://github.com/gospodnetic/appleseed/wiki/May-15th---May-30th-(Community-Bonding-Period))

[May 31<sup>st</sup> – June 2<sup>nd</sup>](https://github.com/gospodnetic/appleseed/wiki/May-31st-%E2%80%93-June-2nd)


## June 5<sup>th</sup> - June 9<sup>th</sup>
* June5<sup>th</sup> - Fixing Issue #1435 with locale changes (GSoC unrelated)

* Building preliminary test scenes
    - several_lights.appleseed - 11 light sources, both NPL and EM
    - point_lights.appleseed - 4 point lights
* LightTree partitioning
    - Going through the existing BVH SAH partitioner
    - Learning about the existing partitioning and sorting code
    - Implementing `MiddlePartitioner`
* Decided to focus only on the NPLs for first
### Next week plan
* Calculate node light energy
* Update `LightSampler::sample()` to use the tree for NPL light sampling
* Sort unit testing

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

### Currently working on:
* light probability
* proper light indexing
* testing for more than one light