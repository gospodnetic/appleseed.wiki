# Google Summer of Code 2017
# Weekly Report on Many-light Sampling Method
Goal of the project is to integrate the new many-light sampling algorithm proposed by Nathan Veghdal

## May 15<sup>th</sup> - May 30<sup>th</sup> (Community Bonding Period)
I started the community bounding period on May 15th. I used the community bonding period mostly for
* familiarizing myself with the code base
* trying to figure out the best way to start the implementation
* reading related literature

## May 31<sup>st</sup> – June 2<sup>nd</sup>
* Created a new source file `lighttree.h/cpp` for `LightTree` implementation
* Placed the `LightTree` class into the `LightSampler`
    - `LightSampler` will remain the wrapper of the `LightTree`
    - `LightTree` takes the lights collected by `LightSampler` as arguments (It will be changed later)
    - `LightTree` and `LightSampler` old code are currently both executed
* Created a new source file `lighttypes.h/cpp` containing `LightSource` base class in order to store both non-physical lights (NPL) and emitting triangles (ET) into the tree under the same type and use the same interface
* Implemented the retrieval of the `LightSource` position for both NPL and ET through `get_position()`
