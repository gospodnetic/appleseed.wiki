# Google Summer of Code 2017
# Weekly Report on Many-light Sampling Method
Goal of the project is to integrate the new many-light sampling algorithm proposed by Nathan Veghdal

1. [May 15<sup>th</sup> - May 30<sup>th</sup> (Community Bonding Period)](https://github.com/gospodnetic/appleseed/wiki/May-15th----May-30th-(Community-Bonding-Period))

2. [May 31<sup>st</sup> – June 2<sup>nd</sup>](https://github.com/gospodnetic/appleseed/wiki/May-31st-%E2%80%93-June-2nd)

3. [June 5<sup>th</sup> - June 9<sup>th</sup>](https://github.com/gospodnetic/appleseed/wiki/June-5th---June-9th)

4. [June 12<sup>st</sup> – June 16<sup>th</sup>](https://github.com/gospodnetic/appleseed/wiki/June-12st%E2%80%93June-16th)

5. [June 19<sup>th</sup> – June 23<sup>rd</sup>](https://github.com/gospodnetic/appleseed/wiki/June-19th-June-23rd)

6. [June 26<sup>th</sup> – June 30<sup>th</sup>](https://github.com/gospodnetic/appleseed/wiki/June-26th---June-30th)

7. [July 3<sup>rd</sup> – July 7<sup>th</sup>](https://github.com/gospodnetic/appleseed/wiki/June-19th-%E2%80%93-June-23rd)

8. [July 10<sup>th</sup> – July 14<sup>th</sup>](https://github.com/gospodnetic/appleseed/wiki/July-10th---14th)
-------------------------------------------------------

* Split the `LightSampler` into `BackwardLightSampler` and `ForwardLightSampler`
  - both `PT` and `SPPM` work, but the `SPPM` reports an error message:
```
cannot build sppm photon map because no photon were stored by the photon tracing pass.
```

### Currently working on:

- `LightSampler` refactoring
  - remove `LightSampler` tests / adjust them to `ForwardLightSampler` and `BackwardLightSampler`
- light tree compatible lights (point lights and emitting triangles) -> light tree
- other lights (spot, directional, sun) -> always evaluate (no CDF)
- add a setting to enable/disable light tree for point lights
- add a setting to enable/disable light tree for emitting triangles
* make `m_light_tree_lights` in `LightSampler` a `LightSourcePointerVector`
* adding projected solid angle light evaluation