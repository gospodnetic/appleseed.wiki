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
-------------------------------------------------------

* Fixed tree node probability calculation - first level probabilites weren't included in computation (Fix in PR #1555)

<table>
<tr>
    <th colspan="2" align="center">Pure EMT scene, different EMT positions comparison</th>
</tr>
<tr>
    <td colspan="2" align="center">Tracking the bugs causing the overall brightness difference and shadows around EMTs</td>
</tr>
<tr>
    <td align="center">CDF</td>
    <td align="center">LT</td>
</tr>
<tr>
    <td><img src="http://i.imgur.com/6pATl0f.png"></td>
    <td><img src="http://i.imgur.com/EyaJ8Gw.png"></td>
</tr>
<tr>
    <td><img src="http://i.imgur.com/cpzUa5e.png"></td>
    <td><img src="http://i.imgur.com/rKBhkvO.png"></td>
</tr>
<tr>
    <td><img src="http://i.imgur.com/Gg3pKB5.png"></td>
    <td><img src="http://i.imgur.com/ZxNN65i.png"></td>
</tr>
<tr>
    <td><img src="http://i.imgur.com/BVQzh6U.png"></td>
    <td><img src="http://i.imgur.com/QHCKuzX.png"></td>
</tr>
<tr>
    <td><img src="http://i.imgur.com/EjyQlbh.png"></td>
    <td><img src="http://i.imgur.com/vzHlg3g.png"></td>
</tr>
<tr>
    <td><img src="http://i.imgur.com/JQ4gkvJ.png"></td>
    <td><img src="http://i.imgur.com/KSyBHj1.png"></td>
</tr>
</table>


<table>
<tr>
    <th colspan="2" align="center">Blender generated Pure EMT scenes, different EMT positions comparison</th>
</tr>
<tr>
    <td colspan="2" align="center">Tracking the bugs causing the overall brightness difference and shadows around EMTs</td>
</tr>
<tr>
    <td colspan="2" align="center">No Cast Indirect Light</td>
</tr>
<tr>
    <td align="center">CDF</td>
    <td align="center">LT</td>
</tr>
<tr>
    <td><img src="http://i.imgur.com/G7cDud7.png"></td>
    <td><img src="http://i.imgur.com/XaRxdOz.png"></td>
</tr>
<tr>
    <td><img src="http://i.imgur.com/AWrkQIU.png"></td>
    <td><img src="http://i.imgur.com/FfMfQbH.png"></td>
</tr>
<tr>
    <td><img src="http://i.imgur.com/F482uba.png"></td>
    <td><img src="http://i.imgur.com/27oqPI9.png"></td>
</tr>
<tr>
    <td><img src="http://i.imgur.com/uxvQCX7.png"></td>
    <td><img src="http://i.imgur.com/ChF3q6c.png"></td>
</tr>
<tr>
    <td colspan="2" align="center">Converging (to compare the overall brightness)</td>
</tr>
<tr>
    <td><img src="http://i.imgur.com/EdxKROn.png"></td>
    <td><img src="http://i.imgur.com/pJATNfy.png"></td>
</tr>
</table>

### Currently working on:

* adding projected solid angle light evaluation