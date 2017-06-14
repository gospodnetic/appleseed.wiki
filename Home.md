# Google Summer of Code 2017
# Weekly Report on Many-light Sampling Method
Goal of the project is to integrate the new many-light sampling algorithm proposed by Nathan Veghdal

## May 15<sup>th</sup> - May 30<sup>th</sup> (Community Bonding Period)
I started the community bounding period on May 15th. I used the community bonding period mostly for
* familiarizing myself with the code base
* trying to figure out the best way to start the implementation
* reading related literature

## May 31<sup>st</sup> – June 2<sup>nd</sup>
### Implementation
* Created a new source file `lighttree.h/cpp` for `LightTree` implementation
* Placed the `LightTree` class into the `LightSampler`
    - `LightSampler` will remain the wrapper of the `LightTree`
    - `LightTree` takes the lights collected by the `LightSampler` as arguments (It will be changed later)
    - `LightTree` and `LightSampler` old code are currently both executed
* Created a new source file `lighttypes.h/cpp` containing `LightSource` base class in order to store both non-physical lights (NPL) and emitting triangles (ET) into the tree under the same type and use the same interface
* Implemented the retrieval of the `LightSource` position for both NPL and ET through `get_position()`

### Test scene creation
* Tried to install Autodesk Maya on Ubuntu 16.04, but did not succeed because Maya was made with RedHat distribution in mind
    - tried to follow the steps given by http://lost-triangle.com/2016/09/05/install-maya-2017-on-ubuntu-16-04/
    - script execution ends in an endless loop when running the command `alien -cv *.rpm`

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