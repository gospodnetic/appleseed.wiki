
* Split the `LightSampler` into `BackwardLightSampler` and `ForwardLightSampler`
  - both `PT` and `SPPM` work, but the `SPPM` reports an error message:
```
cannot build sppm photon map because no photon were stored by the photon tracing pass.
```

  - Problem was the default `RT Direct Lighting` setting, where it should be `SPPM Direct Lighting`
  - SPPM results are the same as the test ref within the test scenes

* Expand the `recursive_node_update()` to save the parent element index and mark the root element.
* `evaluate_pdf` using dynamic probability calculation
  - implemented `light_probabilitiy()` function to return the probability of the selected node
  - expanded `BackwardLightSampler` with `m_currently_sampled_tree_node` to be used with `light_probability()` withing the `evaluate_pdf()`
    - there might be a better way to implement this, instead of creating a member variable but it would probably require passing the index through different functions which wouldn't make much sense in those functions.
* fix _first/second_ rendering bug
  - Problem was that the light sampler is constructed before the scene is set-up. Light sampler built the tree at the construction time when all the lights are known, which is ok, but at that point material properties are still unknown. The material properties are set-up by `MasterRenderer` during `initialize_and_render_frame_sequence()`, which occurs after the LightSampler construction.
  - Therefore I expanded the `BackwardLightSampler` with it's own `on_frame_begin()` and moved the `LightTree:build()` call there.
  - The `on_frame_begin()` is called after the scene is set-up.
* Adjusted the API of the `BackwardLightSampler` so that it can perform both CDF and LT sampling without 
* Implemented the CDF/LT switch in Rendering Settings

* est77 found a bug with OSL shaders
  - source of the bug is use of `edf->get_uncached_max_contribution()`
  - it can't be used with OSL shaders

* dictoon found a bug in the Cornell Box scene
  - a slight darkening can be seen around the ceiling light

* dictoon noticed drastic difference in speed between the LT and the CDF, in terms that LT is slower 
