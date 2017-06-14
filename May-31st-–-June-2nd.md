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
