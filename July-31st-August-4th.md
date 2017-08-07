Last week was all about finding the bug in the light tree. Now that it is fixed (https://github.com/gospodnetic/appleseed/wiki/July-24th-July-28th#bug-a-bug-bug-fixed), it is time to refactor the light tree code and loose some of the brain wrecking logic and polymorphism (which I was quite fond of...).

* Light tree returns one light source index, which we use according to the light type
* Got rid of the `LightSource` polymorphic class altogether
* Build `LightSamplerBase` class to factorize the overlapping code between the `BackwardLightSampler` and `ForwardLightSampler`
* Use lambda functions to clean `LightSamplerBase` from any _knowledge_ of how the `Backward` and `ForwardLightSampler` handle and sort the lights during the collection.
    - There were some concerns regarding code duplication and readability issues when we use lambdas. [Lambda PR](https://github.com/appleseedhq/appleseed/pull/1575)

### Lambda discussion

> We created a LightSamplerBase to contain overlapping functions used by both ForwardLightSampler and BackwardLightSampler. However, some of those functions overlap almost completely. It is this almost part that bugged us. In order to avoid duplication, we moved those functions completely to the LightSamplerBase, which implied that the LightSamplerBase must contain some functions which should logically be only in the BackwardLightSampler (i.e. m_light_tree_lights, and m_use_light_tree).

> We wanted to avoid the useless members using lambdas.

> If we introduce lambdas to the LightSamplerBase there is no duplication whatsoever and useless members are gone...however, I am not so happy with this approach...
> I find it hard to follow and way too much complicated for something that we could have avoided just by leaving the things as they are now and using the m_use_light_tree flag. In that case, however, we have a useless member m_light_tree_lights within ForwardLightSampler
> If I extract the code outside the LightSamplerBase, we will have duplication. To be honest, I don't think we want it even temporarily.

> Also, I can remove the emitting triangle lambda and leave only the non physical light lambda.
> In that case we would at least avoid having useless m_light_tree_lights but the m_use_light_tree would still stay. But, the code would still be hard to follow. The fact that I dislike the most is the need to write code within the initializer list - it is something I don't find logical when reading the code... Also, within that code, we refer to a piece of code which is waaay lower in the file and the reader must scroll up and down to understand what the heck is going on here.

We have decided to go with the option causing small code duplication but it allows us to keep the `LightSamplerBase` focused on the light collection and the sampling. Freeing it from internally stored lambdas and member variables which do not overlap between the samplers.

### Solid Angle Light Evaluation

* Psychopath doesn't have MIS implemented
* Shading point in `pathvertex` can only provide point on the surface to be evaluated, but not the `ShadingPoint` hit before
    - likely, we will have to shoot a ray in reverse from that point to obtain the required `ShadingPoint`