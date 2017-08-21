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

9. [July 17<sup>th</sup> – July 21<sup>st</sup>](https://github.com/gospodnetic/appleseed/wiki/17th-July-to-21st-July)

10. [July 24<sup>th</sup> – July 28<sup>th</sup>](https://github.com/gospodnetic/appleseed/wiki/July-24th-July-28th)

11. [July 31<sup>st</sup> – August 4<sup>th</sup>](https://github.com/gospodnetic/appleseed/wiki/July-31st-August-4th)

12. & 13. [August 7<sup>th</sup> - August 18<sup>th</sup>](https://github.com/gospodnetic/appleseed/wiki/7th-August---18th-August)
-------------------------------------------------------

* SAH partitioner without split stop
<table>
<tr>
    <th colspan="2" align="center">SAH partitioner without the split cost stop - comparison</th>
</tr>
<tr>
    <td>SAH + squared distance</td>
    <td><img src="http://i.imgur.com/Z5aKUBa.png"></td>
</tr>
<tr>
    <td>SAH + solid angle</td>
    <td><img src="http://i.imgur.com/4AIlyiy.png"></td>
</tr>
<tr>
    <td>CDF</td>
    <td><img src="http://i.imgur.com/zu4QgeN.png"></td>
</tr>
</table>

<table>
<tr>
    <th colspan="2" align="center">Squared distance node prob evaluation</th>
</tr>
<tr>
    <td colspan="2" align="center">converging 1s</td>
</tr>
<tr>
    <td>LT + SAH partitioner</td>
    <td><img src="http://i.imgur.com/GQVHk6S.png"></td>
</tr>
<tr>
    <td>LT + Middle partitioner</td>
    <td><img src="http://i.imgur.com/Ek8lLdr.png"></td>
</tr>
<tr>
    <td>CDF</td>
    <td><img src="http://i.imgur.com/7ZtORee.png"></td>
</tr>
</table>

[Nathan's LightTree tests](https://github.com/gospodnetic/appleseed/wiki/July-10th---14th)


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

### Currently working on:
* Implement proprietary LightTree partitioner
  - partitions lights based on:
    - surface
    - intensity
    - orientation
* FIX the rendering artefact in the EMT-NPL scene
* Add reference in the code to the used article

LightTree seem to be working a bit slower than the CDF approach for small number of light sources.

* Produce many light test scenes
  - many NPL light sources
  - many EMT light sources
  - many mixed light sources

### Ideas on Implementing Light Tree Sampling Based on the Light Orientation

* Cone of normals
* K-means of children vertices

### Optimization TODO

* Store items within the `LightTree` nodes
* Store bbox node info within the node itself
* Reduce number of variables set by `recursive_node_update()` (i.e. variables which can be set during the building time)

### Collection of useful papers

* [A Spherical Cap Preserving Parameterization for Spherical Distributions, 2017](http://onrendering.com/data/papers/pivot.pdf)
* [Importance Sampling of Many Lights With Adaptive Tree Splitting](https://sites.google.com/site/ckulla/home/many-lights)