# Google Summer of Code 2017
# Weekly Report on Many-light Sampling Method
Goal of the project is to integrate the new many-light sampling algorithm proposed by Nathan Veghdal

1. [May 15<sup>th</sup> - May 30<sup>th</sup> (Community Bonding Period)](https://github.com/gospodnetic/appleseed/wiki/May-15th----May-30th-(Community-Bonding-Period))

2. [May 31<sup>st</sup> – June 2<sup>nd</sup>](https://github.com/gospodnetic/appleseed/wiki/May-31st-%E2%80%93-June-2nd)

3. [June 5<sup>th</sup> - June 9<sup>th</sup>](https://github.com/gospodnetic/appleseed/wiki/June-5th---June-9th)

4. [June 12<sup>st</sup> – June 16<sup>th</sup>](https://github.com/gospodnetic/appleseed/wiki/June-12st%E2%80%93June-16th)

5. [June 19<sup>th</sup> – June 23<sup>rd</sup>](https://github.com/gospodnetic/appleseed/wiki/June-19th-June-23rd)

6. [June 26<sup>th</sup> – June 30<sup>th</sup>](https://github.com/gospodnetic/appleseed/wiki/June-26th---June-30th)
-------------------------------------------------------

### Last Week Code Cleanup

* remove `distance_based_cdf()` sampling
* move probability calculation from the `LightTree_Node` to the `LightTree` itself
* extract var preparation for probability calculation from the `sample()` function to the `child_node_probabilities()` thus making `sample()` more readable
* extract computation of single node probability into separate function (this function will be changed now on when we want to change the way probability is calculated)
* remove `output_probability()`
* add `draw_tree_structure()` to be used if one want the structure to be outputted as a Vpython file
    - `separate_layers` flag for output control (should every layer be in its separate .py file or not)
* Take only NPL as `LightTree::build()` arguments
    - stop emmiting triangles being stored in the `LightTree` for now
* Return the real index of the light within the `m_non_physical_light_sources` vector. Up until now it was actually returning the index of the light within the `m_light_sources` vector of the `LightTree` which corresponded because there were no other lights

-----

### Code Cleanup Continued...

* Merged `update_level()` and `update_luminance()` into one recursive function which will take care of all node updating
* Extend `LightSampler` NPL handling
    - split found NPL lights according to the light tree compatibility
    - give 0.5 chance to use LightTree opposed to old sampling way. Choose at random
    - rest of the lights are sampled as they were before
* Create a new function within the LightSampler which will effectively just call the `LightTree::sample()` and assign the correct light from the new m_light_tree_lights() vector
* Make this either-or interval in `LightTree::sample()` called by the `compute_outgoing_radiance_light_sampling()` to be split in three parts, not two and call the `new sample_light_tree_lights()` as the third option
    - shift probabilities
* Expand the `compute_outgoing_radiance_light_sampling_low_variance()` by adding the third contribution from the LightTree lights

* Currently the new m_light_tree_lights() vector is also a NonPhysicalLightVector but the plan would be that it changes into LightSource* vector which is also used by the LightTree and then I can just have the reference there

----
<table>
<tr>
    <th align="center" colspan="3">CDF to LightTree comparison</th>
</tr>
<tr>
    <td></td>
    <td align="center">1spp</td>
    <td align="center">10spp</td>
</tr>
<tr>
    <td>low_var CDF</td>
    <td><img src="http://i.imgur.com/gnBey1Y.png"></td>
    <td><img src="http://i.imgur.com/jls8dca.png"></td>
</tr>
<tr>
    <td>Rendering time</td>
    <td align="center">2.8s</td>
    <td align="center">29.5s</td>
</tr>
<tr>
    <td>LightTree</td>
    <td><img src="http://i.imgur.com/o9Rw3y7.png"></td>
    <td><img src="http://i.imgur.com/OfEar0B.png"></td>
</tr>
<tr>
    <td>Rendering time</td>
    <td align="center">0.099s</td>
    <td align="center">0.755s</td>
</tr>
<tr>
    <td>CDF</td>
    <td><img src="http://i.imgur.com/MFfPw81.png"></td>
    <td><img src="http://i.imgur.com/DE7oA8Z.png"></td>
</tr>
<tr>
    <td>Rendering time</td>
    <td align="center">0.08s</td>
    <td align="center">0.667s</td>
</tr>
</table>

The table above shows the comparison of the scene containing 400 point lights rendered using
* **CDF low_var** - For each point of the scene all of the lights are sampled
* **LightTree** - For each point of the scene the contributing light is chosen using light tree
* **CDF** - For each point of the scene the contributing light is chosen at random

The light tree is adjusted to work both with `compute_outgoing_radiance_light_sampling_low_variance()` and `compute_outgoing_radiance_light_sampling()`

* Opened a PR
* Passed 3 rounds of code review with dictoon
* Re-introduced `SamplePoint` member variable to `DirectLightingIntegrator`
* Successfully merged the first major `LightTree` PR, yaaay :)

### Currently working on:

* code cleanup
    - see that the code abides to the Appleseed's coding practice

* adding projected solid angle light evaluation