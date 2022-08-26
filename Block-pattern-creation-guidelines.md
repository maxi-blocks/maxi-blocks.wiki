Video resume:


https://user-images.githubusercontent.com/50477222/186859598-3c38fb1f-3cf7-4098-8ffd-53840736a146.mp4



***

**Question:** What makes a great web design product?

**Answer:** 
* It must be easy to learn. 
* It must match my expectations. 
* It must do the job I need it to do.

As advanced pattern developers, we can make Maxi Blocks easy to learn by showing people the best ways to create patterns. We want people to copy what we do. We should always think about the creator -the person who will use the pattern. 

Patterns should look good, be easy to update, and look the same in the Editor Experience (EE) and the Visitor Experience (VE) - _It must match my expectations._ 

### Here are the benefits of building good patterns: 
1. It will reduce the amount of support tickets. This important because every support ticket means a creator is stuck, and we have to help them. Imagine when we have 100k or 1 million active installations. Even the smallest thing can create a LOT of support demand.
2. Become a 'reference' and example of effective pattern creation and how to use Maxi Blocks. _It must be easy to learn._
3. Achieve lighter patterns, that translates in less code and at the end better SEO and load speed. _It must do the job I need it to do._
4. Make easier and more organic responsive web design.
5. Reduce the possibilities of broken patterns in the future. Less custom css = less chance of unexpected conflicts. 
6. When the Editor Experience (EE) and the Visitor Experience (VE) is the same, it will save creators time. They don't need to verify it looks the same. No double work. _It must match my expectations._

## To achieve these objectives, there are some recommendations while creating patterns:
**Keep a methodology:**
If we all keep the same way to face the same problems on the patterns, our creators not will just copy the way we do it, they will easily modify our patterns as they already know how they work.

**Avoid, when possible (not forbidden) the use of these settings:**

**1. Use position absolute sparingly:``**
The overuse of this setting can break organic and dynamic responsive; it's better if we can rely on the box-model to achieve the same. The use of the Grid under the flex-box concept should resolve most of the cases where position absolute is necessary and will ensure a better UX in editor experience and frontend experience.

**2. Minimise Custom CSS:**
The use of custom CSS has 2 main bad sides: first, creators may don't know how to use it as it is easier to use the controls of the sidebar, and second, they can generate conflicts on future updates if we modify something on the structure of the blocks.

**3. Use less static units:**
Maxi has been designed to be used under proportion units (%,vw etc) that should make the responsiveness easier and faster to implement. The use of static units can break this model and make us needing to change the value of that setting in each breakpoint.

**4. Avoid Empty blocks:**
As we want to become a reference of how to use Maxi for our creators, the use of empty blocks to achieve our frontend objectives may is not the best option. On one side, it will make the editor experience look different with the frontend experience; on the other side, creators may not understand the reason there's an empty block there. That confusion is for sure a bad UX.