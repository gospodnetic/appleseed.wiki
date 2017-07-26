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

### Bug-a-bug-bug

I guess there is no implementation which goes smooth, and my implementation of the `LightTree` is no exception (unfortunately). As much as I try to be really careful and consider different drawbacks and outcomes, I still manage to produce bugs. In the very beginning of the implementation process, we got a bug we desperately tried to resolve for almost two weeks, just to figure out it was a faulty scene. Afterwards came another similar bug, which we found to be caused by the tree structure, and actually appears in Psychopath as well. As I implemented the EMTs, a new bug arose - If a scene contains more than one light source facing different directions, shading points close to an EMT will very often be selected to be shaded by that particular EMT, even though they might be in such position that the light source actually has no impact. (e.g. the shading point lies in the same plain as the EMT).

<table>
<tr>
    <td align="center">CDF</td>
    <td align="center">LT</td>
</tr>
<tr>
    <td align="center" colspan="2">After EMT implementation, scene where Franz caught the bug</td>
</tr>
<tr>
    <td><img src="http://i.imgur.com/BVQzh6U.png"></td>
    <td><img src="http://i.imgur.com/QHCKuzX.png"></td>
</tr>
</table>

I have tried taking the EMT orientation into consideration when evaluating node probability by assigning an orientation vector to an each node of the light tree. In case of leaves - it is the geometric normal of an EMT or (0,0,0) vector for a point light. In case of inner nodes it is an average of its children orientation. The average is definitely not the happiest solution as it easily causes for parent orientation vector to be almost annulled in case of children facing opposite directions, but I thought I would try it. Good news was that I got rid of the pesky shadows close to an EMT, bad news that I got some new - WRONG shadows which also shouldn't be there.

Also, the proposed orientation based solution did seem to have a positive influence in another test scene - vertically symmetrical scene with two rectangular light sources (each subdivided into triangles), one on the ceiling and one on the floor. The lights are of different colors and walls in the scene are 50% grey so that we can clearly see which light affected which point.

<table>
<tr>
    <td align="center">CDF</td>
    <td align="center">LT</td>
</tr>
<tr>
    <td align="center" colspan="2">Cornell Box scene</td>
</tr>
<tr>
    <td><img src="http://i.imgur.com/GGRFPIU.png"></td>
    <td><img src="http://i.imgur.com/igJhcvn.png"></td>
</tr>
<tr>
    <td align="center" colspan="2">Vertically syimmetrical scene</td>
</tr>
<tr>
    <td><img src="http://i.imgur.com/KxtxRpU.png"></td>
    <td><img src="http://i.imgur.com/6MNpOdk.png"></td>
</tr>
<tr>
    <td align="center" colspan="2">Vertically syimmetrical scene before orientation approximation</td>
</tr>
<tr>
    <td align="center" colspan="2"><img src="http://i.imgur.com/F1n7MlY.png"></td>
</tr>
</table>

Franz is still suspicious that the cause of the bug might be because we introduced a bias somewhere. I am not sure what to think, other that I am missing experience to make any finite conclusion.

Is it possible that the distance weighted light tree is inherently biased? Even though we use the random variable when traversing the tree, certain points of the scene are so close to the bounding box nodes that the chances of randomly selecting another bbox are very very very low. Isn't that actually a bias? there are certain parts of the scene which will almost certainly choose one bbox over all the others and never let any other light influence it. That is not really what we want...

Introducing the orientation as an addition to the distance based node weight will get rid of that distance based "bias" (if I am using the term correctly). That is my opinion at least. As for those "weird shadows that appeared" in the first scene. That scene contains 3 pairs of reflecting surfaces of directly opposite orientations my guess is that the averaging step is to blame for the shadows...

Franz suggested to see what happens if I use random probabilities for tree traversal or clamp them. It actually seems to cause decrease in overall brightness of the scene as well as loss of some shadows. I am not sure why is that. I am not sure if I understood Franz right. I hope I did. Anyway, this text came out of need to try and put bug tracking progress into a complete story, I tried with a rubber duck but it ignored me, maybe I get a clearer picture now :) (or someone gets an idea).

### Currently working on:

* adding projected solid angle light evaluation