# Google Summer of Code 2017
# Weekly Report on Many-light Sampling Method
Goal of the project is to integrate the new many-light sampling algorithm proposed by Nathan Veghdal

1. [May 15<sup>th</sup> - May 30<sup>th</sup> (Community Bonding Period)](https://github.com/gospodnetic/appleseed/wiki/May-15th----May-30th-(Community-Bonding-Period))

2. [May 31<sup>st</sup> – June 2<sup>nd</sup>](https://github.com/gospodnetic/appleseed/wiki/May-31st-%E2%80%93-June-2nd)

3. [June 5<sup>th</sup> - June 9<sup>th</sup>](https://github.com/gospodnetic/appleseed/wiki/June-5th---June-9th)

4. [June 12<sup>st</sup> – June 16<sup>th</sup>](https://github.com/gospodnetic/appleseed/wiki/June-12st%E2%80%93June-16th)

5. [June 19<sup>st</sup> – June 23<sup>rd</sup>](https://github.com/gospodnetic/appleseed/wiki/June-19th-June-23rd)

-------------------------------------------------------

* Working on tracking the source of artifacts appearing in the 4 colors point lights test scene

### Bug behavior report

Brighter pixels (here I will call them fireflies but they are more like consistent noise) seem to appear around centers of the BVH volumes
![Bug behaviour](http://i.imgur.com/Tf1GsY0.png)

The box represents the 4 point lights test scene
[x] - marks lights
(x) - marks sampling points for which I have extracted the exact values
(*) - one firefly

- all the sampling points are cherry picked pixels of laying on the plane

```
 -------------.-------------
|             .             |
|             .             |
|     [0]    (a)    [1]     |
|             .             |   
|        (*)  .             |   
|.....(b)....(c)............|
|             .             |
|             .             |
|     [3]     .     [2]     |
|             .             |
|             .             |
 ---------------------------

Light positions:
	[0] [-25 5 -25]
	[1] [ 25 5 -25]
	[2] [ 25 5  25]
	[3] [-25 5  25]

Light intensity: 1

Sampled plane position:
	[0 4 0]

********************
RESULTS (1spp):
********************

Sample point (a)
----------------

	Surface point:
		[0.125000 4.000000 -24.875000]

	Light probabilities:
		[0] 0.413655
		[1] 0.418947
		[2] 0.083564
		[3] 0.083835

	Chosen light:
		[1]

Sample point (b)
----------------

	Surface point:
		[-25.375000 4.000000 -0.375000]

	Light probabilities:
		[0] 0.514710
		[1] 0.000254
		[2] 0.000251
		[3] 0.484786

	Chosen light:
		[3]

Sample point (c)
----------------

	Surface point:
		[0.125000 4.000000 1.375000]

	Light probabilities:
		[0] 0.233997
		[1] 0.238564
		[2] 0.266413
		[3] 0.261026

	Chosen light:
		[2]

Sample point (*)
----------------

	Surface point:
		[-19.375000 4.000000 -2.375000]

	Light probabilities:
		[0] 0.578312
		[1] 0.009937
		[2] 0.009070
		[3] 0.402681

	Chosen light:
		[1]
```
* The light probabilities seem to be consistent to expectations everywhere.
* The tested firefly `(*)` point chose the light `1` but that can be explained by `s`
* If I force the tree to split the nodes so that lights `1` and `2` are in the same volume, the same problem appears around that center
* If I use fixed light probability for the chosen lights, the image brightness differs
* CDF, normally uses 0.25 probability so I compared both CDF and LightTree with fixed probability values

<table>
  <tr>
    <th align="center" colspan="2">4 colored point lights</td>
  </tr>
  <tr>
    <td align="center">CDF</td>
    <td align="center">LightTree</td>
  </tr>
  <tr>
    <td align="center" colspan="2">light probability = 0.25 1spp</td>
  </tr>
  <tr>
    <td><img src="http://i.imgur.com/iKuBYAA.png"/td>
    <td><img src="http://i.imgur.com/eJbcHze.png"</td>
  </tr>
  <tr>
    <td align="center" colspan="2">light probability = 0.25 10spp</td>
  </tr>
  <tr>
    <td><img src="http://i.imgur.com/5D3giNc.png"</td>
    <td><img src="http://i.imgur.com/6c83l4e.png"</td>
  </tr>
  <tr>
    <td align="center" colspan="2">light probability = 1.0 1spp</td>
  </tr>
  <tr>
    <td><img src="http://i.imgur.com/9U8nmda.png"</td>
    <td><img src="http://i.imgur.com/IhAUdMd.png"</td>
  </tr>
  <tr>
    <td align="center" colspan="2">light probability = 1.0 10spp</td>
  </tr>
  <tr>
    <td><img src="http://i.imgur.com/xsKPwXb.png"></td>
    <td><img src="http://i.imgur.com/9pY0lzq.png"></td>
  </tr>
</table>

<table>
  <tr>
    <th align="center" colspan="2">4 white point lights of the same intensity</td>
  </tr>
  <tr>
    <td align="center">CDF</td>
    <td align="center">LightTree</td>
  </tr>
  <tr>
    <td align="center" colspan="2">light probability = 0.25 1spp</td>
  </tr>
  <tr>
    <td><img src="http://i.imgur.com/CAi7uSg.png"/td>
    <td><img src="http://i.imgur.com/a1shwzy.png"</td>
  </tr>
  <tr>
    <td align="center" colspan="2">light probability = 0.25 10spp</td>
  </tr>
  <tr>
    <td><img src="http://i.imgur.com/OjszC0J.png"</td>
    <td><img src="http://i.imgur.com/B70RtqR.png"</td>
  </tr>
  <tr>
    <td align="center" colspan="2">light probability = 1.0 1spp</td>
  </tr>
  <tr>
    <td><img src="http://i.imgur.com/FNYVD9h.png"</td>
    <td><img src="http://i.imgur.com/sfZ84xA.png"</td>
  </tr>
  <tr>
    <td align="center" colspan="2">light probability = 1.0 10spp</td>
  </tr>
  <tr>
    <td><img src="http://i.imgur.com/Zsmaovs.png"></td>
    <td><img src="http://i.imgur.com/p0IPppV.png"></td>
  </tr>
</table>

----
### Distance based CDF sampling function

* Function developed as a tool to compare the effects of light attenuation calculation has on light probability values

<table>
  <tr>
    <th align="center" colspan="4">4 white point lights of the same intensity</td>
  </tr>
  <tr>
    <td align="center" colspan="4">light distance based CDF sampling function</td>
  </tr>
  <tr>
    <td align="center" colspan="2">light attenaution = 1 / distance^2</td>
    <td align="center" colspan="2">light attenuation = 1 / d</td>
  </tr>
  <tr>
    <td align="center">1spp</td>
    <td align="center">10spp</td>
    <td align="center">1spp</td>
    <td align="center">10spp</td>
  </tr>
  <tr>
    <td align="center" colspan="4">capp value 0</td>
  </tr>
  <tr>
    <td><img src="http://i.imgur.com/jejNLR4.png"></td>
    <td><img src="http://i.imgur.com/0KDnt1m.png"></td>
    <td><img src="http://i.imgur.com/4Mb6yRK.png"></td>
    <td><img src="http://i.imgur.com/INeWJxb.png"></td>
  </tr>
  <tr>
    <td align="center" colspan="4">capp value 1.0e-6</td>
  </tr>
  <tr>
    <td><img src="http://i.imgur.com/QRQFS27.png"</td>
    <td><img src="http://i.imgur.com/tgYSpSR.png"</td>
    <td><img src="http://i.imgur.com/MOICw3D.png"</td>
    <td><img src="http://i.imgur.com/tI3s0FL.png"</td>
  </tr>
  <tr>
    <td align="center" colspan="4">capp value 1.0e-5</td>
  </tr>
  <tr>
    <td><img src="http://i.imgur.com/dLHDVGl.png"</td>
    <td><img src="http://i.imgur.com/3HqCTuw.png"</td>
    <td><img src="http://i.imgur.com/28AA9Lk.png"</td>
    <td><img src="http://i.imgur.com/v07lIbG.png"</td>
  </tr>
  <tr>
    <td align="center" colspan="4">capp value 1.0e-4</td>
  </tr>
  <tr>
    <td><img src="http://i.imgur.com/qnnQb5A.png"</td>
    <td><img src="http://i.imgur.com/VLYVXxo.png"</td>
    <td><img src="http://i.imgur.com/ocbdbXo.png"</td>
    <td><img src="http://i.imgur.com/olxKAHi.png"</td>
  </tr>
  <tr>
    <td align="center" colspan="4">capp value 1.0e-3</td>
  </tr>
  <tr>
    <td><img src="http://i.imgur.com/ZdFBzee.png"></td>
    <td><img src="http://i.imgur.com/M9BWGy6.png"></td>
    <td><img src="http://i.imgur.com/tvvtYha.png"></td>
    <td><img src="http://i.imgur.com/TCGf0mF.png"></td>
  </tr>
  <tr>
    <td align="center" colspan="4">capp value 1.0e-2</td>
  </tr>
  <tr>
    <td><img src="http://i.imgur.com/zKJQmGz.png"></td>
    <td><img src="http://i.imgur.com/W7KL1v3.png"></td>
    <td><img src="http://i.imgur.com/v2l5ekc.png"></td>
    <td><img src="http://i.imgur.com/6stCrGi.png"></td>
  </tr>
  <tr>
    <td align="center" colspan="4">capp value 1.0e-1</td>
  </tr>
  <tr>
    <td><img src="http://i.imgur.com/Vqrp9Tk.png"></td>
    <td><img src="http://i.imgur.com/MKAxTja.png"></td>
    <td><img src="http://i.imgur.com/vNpqzEj.png"></td>
    <td><img src="http://i.imgur.com/LU18ENW.png"></td>
  </tr>
  <tr>
    <td align="center" colspan="4">capp value 1.0</td>
  </tr>
  <tr>
    <td><img src="http://i.imgur.com/aDr0KGD.png"></td>
    <td><img src="http://i.imgur.com/WPKO5ao.png"></td>
    <td><img src="http://i.imgur.com/Zo9vQt9.png"></td>
    <td><img src="http://i.imgur.com/wrxo3XK.png"></td>
  </tr>
</table>

* Current conclusion on the source of the bug
    - The source of these fireflies is probably the fact that the samples are too close to the center of the bvh node and therefore the algorithm really focuses on the lights which are within that node, leaving basically no room left for the other lights to have some probability

* Recreated the 4_colored_point_lights test scene using `appleseed.python`

<table>
<tr>
    <th colspan = "2">Comparison of Franz's 4-light test scene to the one I created using python</th>
</tr>
<tr>
    <td align="center">Original</td>
    <td align="center">Python generated</td>
</tr>
<tr>
    <td><img src="http://i.imgur.com/FF0xskx.png"></td>
    <td><img src="http://i.imgur.com/5BFLlOI.png"></td>
</tr>
</table>

* Created an `appleseed.python` based generator of grid point lights test scenes
* Created a 20x20 whit point lights test scene
* Tested 20x20 scene with
    - standard CDF sampling function
    - distance based CDF sampling function
    - LightTree sampling function


<table>
<tr>
    <th colspan = "3">Result comparison for 20x20 point white light scene</th>
</tr>
<tr>
    <th colspan = "3" align="center">1spp</th>
</tr>
<tr>
    <td align="center">Original CDF</td>
    <td align="center">Distance based CDF</td>
    <td align="center">LightTree</td>
</tr>
<tr>
    <td><img src="http://i.imgur.com/pTALf4q.png"></td>
    <td><img src="http://i.imgur.com/5Jm6TFZ.png"></td>
    <td><img src="http://i.imgur.com/IVNgSHT.png"></td>
</tr>
</table>

* Built Psychopath

### Currently working on:

* Figuring out a way to recreate the scene test and output the probabilities at similar points of the scene
* Comparing psychopath light tree creation to appleseed's
* Finding the source of the artifacts appearing on the images rendered using LightTree
* adding projected solid angle light evaluation
* proper light indexing