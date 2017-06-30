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
* Modified Psychopath code to calculate node probabilities based on square distance
* Created output of probabilities in psychopath rust
* Compared appleseed to psychopath probability values at the same points of the scene

```
The box represents the 4 point lights test scene                
[x] - marks lights              
(x) - marks sampling points for which I have extracted the exact values             
(*) - one firefly               
                
- all the sampling points are precisely picked pixels of laying on the plane                
- NOTE that psychopath splits the bboxes around y-axis if the bbox extent is the same               
        hence the sample point (a) from appleseed corresponds to the sample point (b)               
        from psychopath and vice versa              
                
        appleseed                                                   psychopath              
                
 -------------.-------------                       |               -------------.-------------      
|             .             |                      |              |             .             |     
|             .             |                      |              |             .             |     
|     [0]    (a)    [1]     |                      |              |     [3]    (a)    [2]     |     
|             .             |                      |              |             .             |     
|        (*)  .             |                      |              |        (*)  .             |     
|.....(b)....(c)............|                      |              |.....(b)....(c)............|     
|             .             |                      |              |             .             |     
|             .             |                      |              |             .             |     
|     [3]     .     [2]     |                      |              |     [0]     .     [1]     |     
|             .             |                      |              |             .             |     
|             .             |                      |              |             .             |     
 ---------------------------                       |               ---------------------------      
                                                   |                                                
Light positions:                                   |               Light positions:                 
    [0] [-25 5 -25]                                |                   [0] [-25 5 -25]              
    [1] [ 25 5 -25]                                |                   [1] [ 25 5 -25]              
    [2] [ 25 5  25]                                |                   [2] [ 25 5  25]              
    [3] [-25 5  25]                                |                   [3] [-25 5  25]              
                                                   |                                                
Light intensity: 1                                 |               Light intensity: 1               
                                                   |                
Sampled plane position:                            |               Sampled plane position:      
    [0 0 0]                                        |                   [0 0 0]                  
                                                   |                                            
                                                   |                                            
********************                               |               ********************         
RESULTS (1spp):                                    |               RESULTS (1spp):              
********************                               |               ********************         
Sample point (b)                                   |               Sample point (a)             
Sampling pixel                                     |               Sampling pixel                   
        [155 256]                                  |                       [256 128]                        
----------------                                   |               ----------------                         
    Surface point:                                 |               Surface point:               
        [-25.125000 0.000000 0.125000]             |                       [0.06257725 24.874496 0]               
    Light probabilities:                           |                   Light probabilities:
        [0] 0.490355                               |                       [0] 0.4926874
        [1] 0.004894                               |                       [1] 0.0049349214                   
        [2] 0.004874                               |                       [2] 0.0049250834                 
        [3] 0.499876                               |                       [3] 0.49745256             
    Chosen light:                                  |                   Chosen light:                    
        [3]                                        |                       [3]                          
Sample point (a)                                   |               Sample point (b)            
Sampling pixel                                     |               Sampling pixel                   
        [256 155]                                  |                       [128 256]
----------------                                   |               ----------------             
    Surface point:                                 |                   Surface point:         
        [0.125000 0.000000 -25.125000]            |                       [-24.992783 -0.14815617 0]        
    Light probabilities:                           |                   Light probabilities:                       
        [0] 0.412193                               |                       [0] 0.41751176              
        [1] 0.417319                               |                       [1] 0.08539419              
        [2] 0.085120                               |                       [2] 0.41141164              
        [3] 0.085369                               |                       [3] 0.085682325              
    Chosen light:                                  |                   Chosen light:                    
        [3]                                        |                       [0]                          
Sample point (c)                                   |               Sample point (c)             
Sampling pixel                                     |               Sampling pixel                   
        [256 256]                                  |                       [256 256]                    
----------------                                   |               ----------------                     
    Surface point:                                 |                   Surface point:                   
        [0.125000 0.000000 0.125000]               |                       [0.1408844 0.09086609 0] 
    Light probabilities:                           |                   Light probabilities:             
        [0] 0.246389                               |                       [0] 0.24688587
        [1] 0.251160                               |                       [1] 0.24961947
        [2] 0.253647                               |                       [2] 0.2503517
        [3] 0.248804                               |                       [3] 0.25314292
    Chosen light:                                  |                   Chosen light:                    
        [0]                                        |                       [2]                          
Sample point (*)                                   |               Sample point (*)              
Sampling pixel                                     |               Sampling pixel                   
        [166 254]                                  |                       [254 166]                   
----------------                                   |               ----------------                     
    Surface point:                                 |                   Surface point:                   
        [-22.375000 0.000000 -0.375000]            |                       [-0.30699444 17.609127 0]        
    Light probabilities:                           |                   Light probabilities:                       
        [0] 0.507112                               |                       [0] 0.020885654      
        [1] 0.007004                               |                       [1] 0.020627238      
        [2] 0.006914                               |                       [2] 0.48968256      
        [3] 0.478971                               |                       [3] 0.46880448      
    Chosen light:                                  |                   Chosen light:                              
        [3]                                        |                       [2]                  
   
```

* Compared test scenes between appleseed and pyschopath

<table>
<tr>
    <th colspan = "2">Comparison of the 4-light test scene rendering between Appleseed and Psychopath</th>
</tr>
<tr>
    <td colspan = "2" align="center">Node probabilities are always 0.5, rendered at 64spp</td>
</tr>
<tr>
    <td align="center">Appleseed</td>
    <td align="center">Psychopath</td>
</tr>
<tr>
    <td><img src="http://i.imgur.com/bNRGLjT.png"></td>
    <td><img src="http://i.imgur.com/KtooL2y.png"></td>
</tr>
</table>

### The Bug is found!
The truth is - there wasn't actually a bug to begin with... not that big one we were looking for, at least. But several good things did come out of this 2-week long hunt. We found several smaller bugs along the way, we tested distance based CDF sampling, I built Psychopath, played with it's code and got to try Rust a bit, also I was learning as much as I can about everything in hope I will get that "A-HA!" moment. :) 

Every day Franz, Nathan and Esteban were here to help, provide me with some new insights and have a go at finding possible source. With every day it felt closer...but not that much that the feeling was "I'm gonna get you tomorrow!". But we did it!

So, where was the actual problem? It was in the test scene itself, the lights we used were 3ds Max Omni lights and not plain point lights. The light's all had the parameter `decay_exponent` set to 0 and that was what was causing us all the trouble :)

Here are the steps and results:

While trying to figure out what goes terribly wrong and where exactly we thought we would compare points in the image appears to the LightTree structure.
<table>
<tr>
    <th>`LightTree` structure overlay over the the image</th>
</tr>
<tr>
    <td><img src="http://i.imgur.com/l7G0RYO.png"></td>
</tr>
</table>

* Figured it is not really all 400 lights visible in the scene
* Fixed the light generator python script to position lights so that all of them are visible in the scene
* Switched the test scene to use only basic point lights

<table>
<tr>
    <th colspan="3">LightTree to original CDF and Psychopath light sampling comparison</th>
</tr>
<tr>
    <td colspan="3" align="center">4 colored point lights</td>
</tr>
<tr>
    <td align="center"></td>
    <td align="center">1spp</td>
    <td align="center">10spp</td>
</tr>
<tr>
    <td align="center">`LightTree`</td>
    <td align="center"><img src="http://i.imgur.com/5gPMqVr.png"></td>
    <td align="center"><img src="http://i.imgur.com/tNDRMUg.png"></td>
</tr>
<tr>
    <td align="center">`CDF`</td>
    <td align="center"><img src="http://i.imgur.com/o3hooi6.png"></td>
    <td align="center"><img src="http://i.imgur.com/IlnhKlD.png"></td>
</tr>
<tr>
    <td align="center">`Psychopath`</td>
    <td align="center"><img src="http://i.imgur.com/4K9X51c.png"></td>
    <td align="center"><img src="http://i.imgur.com/aveWhLw.png"></td>
</tr>
<tr>
    <td colspan="3" align="center">20x20 white point lights</td>
</tr>
<tr>
    <td align="center"></td>
    <td align="center">1spp</td>
    <td align="center">10spp</td>
</tr>
<tr>
    <td align="center">`LightTree`</td>
    <td align="center"><img src="http://i.imgur.com/BVDEVor.png"></td>
    <td align="center"><img src="http://i.imgur.com/J6w7vU1.png"></td>
</tr>
<tr>
    <td align="center">`CDF`</td>
    <td align="center"><img src="http://i.imgur.com/Ls0p1nw.png"></td>
    <td align="center"><img src="http://i.imgur.com/3wY8Un0.png"></td>
</tr>
<tr>
    <td align="center">`Psychopath`</td>
    <td align="center"><img src="http://i.imgur.com/DSGM9Q6.png"></td>
    <td align="center"><img src="http://i.imgur.com/Mruy4fY.png"></td>
</tr>
</table>


<table>
<tr>
    <th align="center" colspan="3">5sec converging</td>
</tr>
<tr>
    <td align="center">LightTree</td>
    <td align="center">CDF</td>
</tr>
<tr>
    <td align="center"><img src="http://i.imgur.com/vjvK4i1.png"></td>
    <td align="center"><img src="http://i.imgur.com/LHwEDd8.png"></td>
</tr>
<tr>
    <td align="center">LightTree</td>
    <td align="center">CDF</td>
</tr>
<tr>
    <td align="center"><img src="http://i.imgur.com/2hN8dft.png"></td>
    <td align="center"><img src="http://i.imgur.com/TC85gta.png"></td>
</tr>
</table>

### Code Cleanup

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

### Currently working on:

* code cleanup
    - remove `update_level()`
    - see that the code abides to the Appleseed's coding practice
* Extend `LightSampler` NPL handling
    - add `LightTreeCompliant` flag to `Light` class
    - split found NPL lights according to the `LightTreeCompliant` flag
        - rest of the lights should be sampled as they were before
* adding projected solid angle light evaluation