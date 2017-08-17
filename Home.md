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
-------------------------------------------------------

### Solid Angle Light Evaluation

* Psychopath doesn't have MIS implemented
* Shading point in `pathvertex` can only provide point on the surface to be evaluated, but not the `ShadingPoint` hit before
    - both `DirectLightIntegrator` and `PathTracer` have knowledge about the parent shading point, we just need to expose it to the `PathVertex`
    - I am currently working on it, but it seems that I am missing a condition when assigning it so I get an assertion error right now

* Store all shading points of a single path into a memory arena within the PathTracer
* Store last parent shading point
* Expose the parent shading point to the `PathVertex`

* use `ShadingPoint` instead of a regular point in node evaluation
* Use parent shading point for `evaluate_pdf` both in `DirectLightIntegrator` and `PathTracer`
* added projected solid angle light evaluation

* debugged edge case output from `sub_hemispherical_light_source_contribution()` when node probabilities `p1` and `p2` are of similar values with different signs which is illegal!
e.g.
```
approx_contribution p1:   -5.144703
approx contribution p2:    5.185083
                 total:    0.040380
                    p1:   -127.405693
                    p2:    128.405701
```
  * The bug was introduced with the solid angle eval approach
  * FIX: handle an edge case where a negative 0 is returned

<table>
<col width=50%>
<col width=50%>
<tr>
    <th colspan="2" align="center">Light tree with hemispherical light source approximation</th>
</tr>
<tr>
    <td colspan="2" align="center">converging 30s</td>
</tr>
<tr>
    <td align="center">CDF</td>
    <td align="center">LightTree</td>
</tr>
<tr>
    <td><img src="http://i.imgur.com/CmGRsRq.png"></td>
    <td><img src="http://i.imgur.com/xfsWbhe.png"></td>
</tr>
<tr>
    <td colspan="2" align="center">converging 1min</td>
</tr>
<tr>
    <td><img src="http://i.imgur.com/U3P4AF3.png"></td>
    <td><img src="http://i.imgur.com/O0NQA6H.png"></td>
</tr>
</table>

<table>
<tr>
    <th colspan="2" align="center">Light Tree node evaluation comparison</th>
</tr>
<tr>
    <td align="center">Squared distance</td>
    <td align="center">Hemispherical light approximation</td>
</tr>
<tr>
    <td colspan="2" align="center">25spp</td>
</tr>
<tr>
    <td><img src="http://i.imgur.com/zVEYU98.png"></td>
    <td><img src="http://i.imgur.com/57FbTVC.png"></td>
</tr>
</table>

<table>
<tr>
    <th colspan="2" align="center">NPL-EMT mixed evaluation</th>
</tr>
<tr>
    <td align="center">CDF</td>
    <td align="center">lightTree</td>
</tr>
<tr>
    <td colspan="2" align="center">converging</td>
</tr>
<tr>
    <td><img src="http://i.imgur.com/6W7Nczw.png"></td>
    <td><img src="http://i.imgur.com/4etKg0m.png"></td>
</tr>
</table>

The new hemispherical approximation produces a defect in rendering with the EMT-NPL scene. (shadow to light transition on the sphere)

* Built an many EMT light test scene containing 50,340 EMTs
  - use of LightTree reduces noise at 16spp but doesn't offer speed improvement

<table>
<tr>
    <th colspan="2" align="center">Appleseed basement workshop scene</th>
</tr>
<tr>
    <td colspan="2" align="center"><img src="http://i.imgur.com/E5JmtQn.png"></td>
</tr>
<tr>
    <td align="center">CDF</td>
    <td align="center">LightTree</td>
</tr>
<tr>
    <td colspan="2" align="center">16spp</td>
</tr>
<tr>
    <td align="center"><img src="http://i.imgur.com/VUaOGGN.png"></td>
    <td align="center"><img src="http://i.imgur.com/cUUhGD3.png"></td>
</tr>
<tr>
    <td colspan="2" align="center">Converging 1 min</td>
</tr>
<tr>
    <td align="center"><img src="http://i.imgur.com/4LbK7Gg.png"></td>
    <td align="center"><img src="http://i.imgur.com/QmoFanU.png"></td>
</tr>
</table>

* Tested `SAHPartitioner` with the current LightTree
  - `SAHPartitioner` does not produce correct result because it doesn't force the split for overlapping bboxes
  - Such behavior results with multiple EMTs being stored in a single node and makes the rendering incorrect because some lights get completely ignored.

<table>
<tr>
    <th align="center">SAH partitioner test</th>
</tr>
<tr>
    <td align="center">Middle partitioner</td>
</tr>
<tr>
    <td align="center"><img src="http://i.imgur.com/5vX9BjP.png"></td>
</tr>
<tr>
    <td align="center">Median partitioner</td>
</tr>
<tr>
    <td align="center"><img src="http://i.imgur.com/bBii74m.png"></td>
</tr>
<tr>
    <td align="center">SAH partitioner</td>
</tr>
<tr>
    <td align="center"><img src="http://i.imgur.com/KDQu6EW.png"></td>
</tr>
</table>

<table>
<tr>
    <th align="center">SAH partitioner test 4x16 triangles</th>
</tr>
<tr>
    <td align="center">Middle partitioner</td>
</tr>
<tr>
    <td align="center"><img src="http://i.imgur.com/gUqbqvx.png"></td>
</tr>
<tr>
    <td align="center">SAH partitioner</td>
</tr>
<tr>
    <td align="center"><img src="http://i.imgur.com/Duw5Q88.png"></td>
</tr>
</table>

EMT light probabilities for a single pixel nest to the EMT:
```
SAH
1) 114 154; 7 nodes; depth 2
Light 0 probability: 0.027587
Light 8 probability: 0.823177
Light 4 probability: 0.054348
Light 12 probability: 0.094887

Middle; 31 nodes; depth 4
1) 114 154
Node probability: 0.182459
Node probability: 0.182459
Node probability: 0.182459
Node probability: 0.182459
Node probability: 0.005443
Node probability: 0.005443
Node probability: 0.005443
Node probability: 0.005443
Node probability: 0.043488
Node probability: 0.043488
Node probability: 0.043488
Node probability: 0.043488
Node probability: 0.018610
Node probability: 0.018610
Node probability: 0.018610
Node probability: 0.018610

``` 

* Discussed BVH partitioning significance with Franz and Esteban
  - we decided to implement a new partitioner for the `LightTree`

* `LightTreePartitioner`
  - partitions lights based on:
    - surface
    - intensity
    - orientation

### Currently working on:
* Implement proprietary LightTree partitioner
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