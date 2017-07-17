
* Fixed minor radiance bug found by dictoon over the weekend ([#1515](https://github.com/appleseedhq/appleseed/issues/1515))
* Locale hack PR ([#1435](https://github.com/appleseedhq/appleseed/issues/1435))
* Generated 1000x1000 light scene
* Generated Appleseed logo image based 100x100 light scene
* Compared CDF2LT on the Appleseed light scene

<table>
<tr>
    <th colspan="3">CDF to LightTree comparison</td>
</tr>
<tr>
    <td align="center" colspan="3">1spp</td>
</tr>
<tr>
    <td valign="top">CDF</td>
    <td><img src="http://i.imgur.com/cErJs2W.png"></td>
    <td valign="bottom">LightTree</td>
</tr>
<tr>
    <td align="center" colspan="3">25spp</td>
</tr>
<tr>
    <td valign="top">CDF</td>
    <td><img src="http://i.imgur.com/Ene2GFy.png"></td>
    <td valign="bottom">LightTree</td>
</tr>
<tr>
    <td align="center" colspan="3">2min converging</td>
</tr>
<tr>
    <td valign="top">CDF</td>
    <td><img src="http://i.imgur.com/L7TPlKz.png"></td>
    <td valign="bottom">LightTree</td>
</tr>
</table>

<table>
<tr>
    <td>Some artifacts are still apearing on the NPL test scene. It seems to me that they are following the tree structure. I still suspect the problem is when the sampling pixel is very close to a center of higher level bboxes (approx first three layers). When it is around center, that bbox gets extremely high probability thus giving the other bbox virtually no chance to get selected.</td>
</tr>
<tr>
    <td align="center"><img src="http://i.imgur.com/VRMmN5s.png"></td>
</tr>
</table>

* Added emitting light triangles (EMT) to the `LightTree` and handle for non `low_var` sampling
* Created EMT python generator
* Compared CDF to LT for pure EMT scene

<table>
<col width=50%>
<col width=50%>
<tr>
    <th align="center" colspan="2">CDF to LightTree comparison</td>
</tr>
<tr>
    <td align="center" colspan="2">Emitting triangle scene</td>
</tr>
<tr>
    <td align="center">CDF</td>
    <td align="center">LightTree</td>
</tr>
<tr>
    <td align="center" colspan="2">1spp</td>
</tr>
</tr>
<tr>
    <td><img src="http://i.imgur.com/wvjYmhN.png"></td>
    <td><img src="http://i.imgur.com/vL51Ngd.png"></td>
</tr>
<tr>
    <td align="center" colspan="2">10spp</td>
<tr>
    <td><img src="http://i.imgur.com/UJNK6Lu.png"></td>
    <td><img src="http://i.imgur.com/kf5fbCy.png"></td>
</tr>
<tr>
    <td align="center" colspan="2">1min converging</td>
</tr>
<tr>
    <td><img src="http://i.imgur.com/Vtosduz.png"></td>
    <td><img src="http://i.imgur.com/ILoB8t0.png"></td>
</tr>
</table>

* Nathan recreated the 100x100 point lights scene and discovered that the BVH tree structure causes the artifacts to appear in Psychopath as well

<table>
<tr>
    <td>16 spp, inverse square distance from the center of nodes for importance estimate</td>
    <td><img src="http://perm.cessen.com/2017/light_sampling/light_tree_100x100_point.png"></td>
</tr>
<tr>
    <td>16 spp, projected solid angle for importance estimate</td>
    <td><img src="http://perm.cessen.com/2017/light_sampling/light_tree_100x100_sphere.png"></td>
</tr>
<tr>
    <td>16spp, projected solid angle for importance estimate, accounting for lambertian BSDF on the plane</td>
    <td><img src="http://perm.cessen.com/2017/light_sampling/light_tree_100x100_sphere.png"></td>
</tr>
<tr>
    <td>16spp, projected solid angle, lambertian BSDF, 32arity tree</td>
    <td><img src="http://perm.cessen.com/2017/light_sampling/light_tree_100x100_sphere_lambert_32_arity.png"></td>
</tr>
</table>

* Tried to fix the problem with light sampling for points close to BVH centers
  - idea: If a probability of a node exceeds 0.95, assign a random probability to that node and calculate the probability of the other node based on it.
  - spoiler alert: it doesn't work, but the pattern looks funny :)
![](http://i.imgur.com/TxM72DY.png)

* Handle emitting triangles for `low_variance` sampling
  - the triangles are stored within the tree but the EMT sampling needs to be adjusted
* Emitting triangles can not be handled currently as the design assumes static triangle probability assignment during the triangle collection phase
* Identified bug with `SPPM`
  - currently the `LightSampler` always builds the tree and extracts light-tree compatible lights into a separate vector
  - the SPPM calls the old `LightSampler.sample()` function which samples only the `m_non_physical_lights` vector
* Decided to split the `LightSampler` into two different light samplers - `ForwardLightSampler` and `BackwardLightSampler` depending to forward and backward tracing approach