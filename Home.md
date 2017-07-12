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
-------------------------------------------------------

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
    <td align="center" colspan="2"><b>Note that the CDF here uses LightTree for NPL sampling, that is to be changed and updated for comparison!</b></td>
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
    <td><img src="http://i.imgur.com/IlC9bHZ.png"></td>
    <td><img src="http://i.imgur.com/3VVWuEN.png"></td>
</tr>
<tr>
    <td align="center" colspan="2">10spp</td>
<tr>
    <td><img src="http://i.imgur.com/GqOCdJL.png"></td>
    <td><img src="http://i.imgur.com/ve0tvF0.png"></td>
</tr>
<tr>
    <td align="center" colspan="2">1min converging</td>
</tr>
<tr>
    <td><img src="http://i.imgur.com/TlvbMzl.png"></td>
    <td><img src="http://i.imgur.com/SsE6Ox1.png"></td>
</tr>
</table>

* Handle emitting triangles for `low_variance` sampling

<table>
<col width=33.3%>
<col width=33.3%>
<col width=33.3%>
<tr>
    <th align="center" colspan="3">CDF to LightTree comparison</th>
</tr>
<tr>
    <td align="center" colspan="3">Mixed NPL EMT scene</td>
</tr>
<tr>
    <td align="center">CDF</td>
    <td align="center">LightTree</td>
    <td align="center">CDF (low variance)</td>
</tr>
<tr>
    <td align="center" colspan="3">1spp</td>
</tr>
<tr>
    <td align="center"><img src="http://i.imgur.com/e35JlqU.png"></td>
    <td align="center"><img src="http://i.imgur.com/9Qpe3dt.png"></td>
    <td align="center"><img src="http://i.imgur.com/7tv5zWY.png"></td>
</tr>
<tr>
    <td align="center" colspan="3">10spp</td>
</tr>
<tr>
    <td align="center"><img src="http://i.imgur.com/JlkGRSk.png"></td>
    <td align="center"><img src="http://i.imgur.com/E0nyOn0.png"></td>
    <td align="center"><img src="http://i.imgur.com/iKCp6lp.png"></td>
</tr>
<tr>
    <td align="center" colspan="3">converging 15s</td>
</tr>
<tr>
    <td align="center"><img src="http://i.imgur.com/vrHywg1.png"></td>
    <td align="center"><img src="http://i.imgur.com/5zQwgXV.png"></td>
    <td align="center"><img src="http://i.imgur.com/CZTHULQ.png"></td>
</tr>
</table>

### Currently working on:

* Create mixed NPL and EMT test scene
* make `m_light_tree_lights` in `LightSampler` a `LightSourcePointerVector`
* adding projected solid angle light evaluation