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