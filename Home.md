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
Last week was all about finding the bug in the light tree. Now that it is fixed (https://github.com/gospodnetic/appleseed/wiki/July-24th-July-28th#bug-a-bug-bug-fixed), it is time to refactor the light tree code and loose some of the brain wrecking logic and polymorphism (which I was quite fond of...).

* Light tree returns one light source index, which we use according to the light type
* Got rid of the `LightSource` polymorphic class altogether

### Currently working on:

* Build `LightSamplerBase` class to factorize the overlapping code between the `BackwardLightSampler` and `ForwardLightSampler`
* adding projected solid angle light evaluation

### Optimization TODO

* Store items within the `LightTree` nodes
* Store bbox node info within the node itself
* Reduce number of variables set by `recursive_node_update()` (i.e. variables which can be set during the building time)