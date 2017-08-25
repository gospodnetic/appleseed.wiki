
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

<table>
<col width=50%>
<col width=50%>
<tr>
    <th colspan="2" align="center">Appleseed 2 Psychopath comparison</th>
</tr>
<tr>
    <td align="center">Appleseed</td>
    <td align="center">Psychopath</td>
</tr>
<tr>
    <td colspan="2" align="center">16spp</td>
</tr>
<tr>
    <td colspan="2" align="center">Middle Partitioner + squared distance</td>
</tr>
<tr>
    <td><img src="http://i.imgur.com/Ryu3xUM.jpg"></td>
    <td>n/a</td>
</tr>
<tr>
    <td colspan="2" align="center">Middle Partitioner + solid angle</td>
</tr>
<tr>
    <td><img src="http://i.imgur.com/wDVkspi.jpg"></td>
    <td>n/a</td>
</tr>
<tr>
    <td colspan="2" align="center">SAH Partitioner + squared distance</td>
</tr>
<tr>
    <td><img src="http://i.imgur.com/iYO26xO.jpg"></td>
    <td><img src="http://perm.cessen.com/2017/light_sampling/light_tree_100x100_point.png"></td>
</tr>
<tr>
    <td colspan="2" align="center">SAH Partitioner + solid angle</td>
</tr>
<tr>
    <td><img src="http://i.imgur.com/eWcnUAp.jpg"></td>
    <td><img src="http://perm.cessen.com/2017/light_sampling/light_tree_100x100_sphere.png"></td>
</tr>
</table>

* It seems that appleseed's and psychopath's SAH partitioners do not behave the same.
  - I would expect it to behave very similar to middle partitioner in this case, where the lights are uniformly distributed over the scene, but it never performs the horizontal split

* The partitioners did not behave the same because the surface of vertical bbox is smaller than the surface of the rectangular bbox (containing the same number of light sources) and therefore the partitioner was still not splitting along the longest dimension.

```


1 2 1
-----
*   *|   1
     |   2
*   *|   1
     |   2
*   *|   1
     |   2
*   *|   1

 -----
|*   *|
|     | A = 4 * 4 = 16
|*   *|
 -----

 -
|*|
| |
|*|
| | A = 10 * 1
|*|
| |
|*|
 -
```

* After modifying SAH to split along the longest dim:

<table>
<col width=50%>
<col width=50%>
<tr>
    <th colspan="2" align="center">Appleseed 2 Psychopath longest dimension split SAH comparison</th>
</tr>
<tr>
    <td align="center">Appleseed</td>
    <td align="center">Psychopath</td>
</tr>
<tr>
    <td colspan="2" align="center">16spp</td>
</tr>
<tr>
    <td colspan="2" align="center">SAH Partitioner + squared distance</td>
</tr>
<tr>
    <td><img src="http://i.imgur.com/5fGtox6.jpg"></td>
    <td><img src="http://perm.cessen.com/2017/light_sampling/light_tree_100x100_point.png"></td>
</tr>
<tr>
    <td colspan="2" align="center">SAH Partitioner + solid angle</td>
</tr>
<tr>
    <td><img src="http://i.imgur.com/5EB447B.jpg"></td>
    <td><img src="http://perm.cessen.com/2017/light_sampling/light_tree_100x100_sphere.png"></td>
</tr>
</table>

* Add reference in the code to the used article
* FIX the rendering artifact in the EMT-NPL scene
  - source of the problem was that the contribution returned zero contribution for some cases, which would cause the overall light probability to be zero as well
  - fixed it by returning value slightly greater than zero

<table>
<tr>
    <th colspan="2" align="center">EMT-NPL scene</th>
</tr>
<tr>
    <td align="center">CDF</td>
    <td align="center">LightTree with hemispherical light approximation</td>
</tr>
<tr>
    <td><img src="http://i.imgur.com/hXECLVT.png"></td>
    <td><img src="http://i.imgur.com/4SpTuOM.png"></td>
</tr>
</table>

* Improved sub-hemispherical light approximation
  - in case of point being outside of the node, evaluate it using square distance light attenuation instead of surface area.

<table>
<tr>
    <th colspan="2" align="center">Improved sub-hemispherical approx</th>
</tr>
<tr>
    <td colspan="2" align="center">16spp</td>
</tr>
<tr>
    <td align="center">Hemispherical light approx</td>
    <td><img src="http://i.imgur.com/Ryu3xUM.jpg"></td>
</tr>
<tr>
    <td align="center">Improved hemispherical light approx</td>
    <td><img src="http://i.imgur.com/VWSqw28.png"></td>
</tr>
</table>

<table>
<tr>
    <th colspan="2" align="center">Improved sub-hemispherical approx</th>
</tr>
<tr>
    <td colspan="2" align="center">16spp</td>
</tr>
<tr>
    <td align="center">CDF</td>
    <td><img src="http://i.imgur.com/QNHc0uZ.png"></td>
</tr>
<tr>
    <td align="center">Improved hemispherical light approx</td>
    <td><img src="http://i.imgur.com/p8EuhgV.png"></td>
</tr>
<tr>
    <td align="center">Hemispherical light approx</td>
    <td><img src="http://i.imgur.com/akmrQJt.png"></td>
</tr>
</table>

### Currently working on:
* Implement proprietary LightTree partitioner
  - partitions lights based on:
    - surface
    - intensity
    - orientation

* Produce many light test scenes
  - many NPL light sources
  - many mixed light sources

### Ideas on Implementing Light Tree Sampling Based on the Light Orientation

* Cone of normals
* K-means of children vertices

### Optimization TODO

* Store items within the `LightTree` nodes
* Store bbox node info within the node itself
* Reduce number of variables set by `recursive_node_update()` (i.e. variables which can be set during the building time)