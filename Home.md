# Google Summer of Code 2017
# Weekly Report on Many-light Sampling Method
Goal of the project is to integrate the new many-light sampling algorithm proposed by Nathan Veghdal

1. [May 15<sup>th</sup> - May 30<sup>th</sup> (Community Bonding Period)](https://github.com/gospodnetic/appleseed/wiki/May-15th---May-30th-(Community-Bonding-Period))

2. [May 31<sup>st</sup> – June 2<sup>nd</sup>](https://github.com/gospodnetic/appleseed/wiki/May-31st-%E2%80%93-June-2nd)

3. [June 5<sup>th</sup> - June 9<sup>th</sup>](https://github.com/gospodnetic/appleseed/wiki/June-5th---June-9th)

4. [June 12<sup>st</sup> – June 16<sup>th</sup>](https://github.com/gospodnetic/appleseed/wiki/June-12st%E2%80%93June-16th)

-------------------------------------------------------

### Last week results
![CDF sample](http://i.imgur.com/rY9MRQ7.png) 

CDF sample

![LightTree sample](http://i.imgur.com/UPHwzX6.png)

LightTree sample

-------------------------------------------------------

* Fixed the tree middle partitioner to produce a balanced tree

![LightTree](http://i.imgur.com/7Z352nZ.png)

LightTree with balanced `MiddlePartitioner`

![LightTree](http://i.imgur.com/gNJoz5e.png)

LightTree converging

* Added the `inverse_distance_falloff again into the probability calculation

![LT](http://i.imgur.com/qjkEQGG.png)

`probability = m_node_energy * inverse_distance_falloff * inverse_surface_area;`

![LT](http://i.imgur.com/WwUSTUJ.png)

Converging

![LT](http://i.imgur.com/ke6k9So.png)

`probability = m_node_energy * inverse_distance_falloff`

![LT](http://i.imgur.com/Z1WZhvT.png)

Converging

-------------------------------------------------------

![CDF](http://i.imgur.com/TMzIVP3.png)

CDF at 16 samples per pixel and diffuse bounce set to 0

Comparison of different partitioners at 16 samples per pixel and diffuse bounce set to 0

![Middle](http://i.imgur.com/r0HO0RK.png)

`MiddlePartitioner`


![Mean](http://i.imgur.com/rpiuAMR.png)

`MeanPartitioner`


![SAH](http://i.imgur.com/dsZwNwU.png)

`SAHPartitioner`

----------------------------

* Fixed a bug when calculating node energy (only the red component was used)
* Compared use of luminance for node energy value to luminance approximation (spectrum average)
    - luminance produces slightly less noise in blue area (we can ignore it for now)

![Luminance](http://i.imgur.com/AghFRLK.png)

Luminance

![Luminance approximation](http://i.imgur.com/TWG8eFU.png)

Luminance approximation

* Fixed distance falloff bug - distance between the sampling point and the bbox was squared twice

#### Rendering results for the 4 colored lights test scene:

![16sppx](http://i.imgur.com/ZFCnojF.png)

1 sppx

![Converging](http://i.imgur.com/m3wU1NC.png)

Converging

---
*CDF reference*

![1sppx](http://i.imgur.com/gmbFjJw.png)

1sppx

![Converging](http://i.imgur.com/nL1aB2I.png)

Converging

#### Rendering results for the 3 white point lights test scene:

![1sppx](http://i.imgur.com/nMrH7Ns.png)

1sppx

![16sppx](http://i.imgur.com/FtwpBJI.png)

16sppx

![Converging](http://i.imgur.com/Vya1Du6.png)

Converging


---
*CDF reference*

![1sppx](http://i.imgur.com/jeMWN7q.png)

1sppx

![16sppx](http://i.imgur.com/C5R7nCU.png)

16sppx


![Converging](http://i.imgur.com/b2V0dhD.png)

Converging

-----

* Created unit tests for `MiddlePartitioner`
    - in 2d with ASCII graphics

* Tested for more than 2 lights
    - <s>fireflies occur due to probability being evaluated only based on the distance of the light</s>
    - sampling artifacts appear for samples in between two lights of the same intensity
* Nathan produced test images with probability being evaluated only based on the distance of the light - it doesn't produce a bug

![10spp](http://perm.cessen.com/2017/light_sampling/10spp_light_tree.png)
10spp


![1spp](http://perm.cessen.com/2017/light_sampling/1spp_light_tree.png)
1spp

* Visualized LightTree structure using VPython
    - found a minor bug when defining NLS volume box (AABB constructor arguments min and max were switched)

* Determined that tree structure looks good and probability calculations seem to be calculated as expected.

### Currently working on:

* Finding a source of artifacts appearing on the images rendered using LightTree
* adding projected solid angle light evaluation
* proper light indexing