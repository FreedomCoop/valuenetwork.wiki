This is an early page about recipes. They have evolved some since then. Here is a new page about [different recipe types](https://github.com/valnet/valuenetwork/wiki/Recipe-Types).

Recipes are intended to contain all the information required to manufacture a product.

They are combinations of bills of material, processing instructions (routings), other inputs like labor and equipment requirements, and possible suppliers for the inputs.

This kind of structure arose in manufacturing systems in the 1990's. In the olden days (and often still today), manufacturing systems used separate bills of material (boms) and routings, where the routings were a linear list of processing steps and the bom was a tree.

The next stage of evolution was routed bills: where each bom component was connected to the routing step where it was an input. 

Then came [bills of manufacturing](http://www.mikeonmanufacturing.com/mike-on-manufacturing/2016/06/why-your-small-business-needs-a-bill-of-manufacturing-and-not-a-bill-of-materials.html) and [supply chain bills](http://www.profitpt.com/distribution/managing-your-supply-chain-bill-of-materials-that-is/).

But process manufacturing, like food processing, working with powders and fluids, required another stage of evolution, where the processes become connected not as a linked list (like a routing), but as an [input-process-output](https://en.wikipedia.org/wiki/IPO_model) (IPO) structure, where the processes are connected by the resource flows between them, where the output of one process becomes the input to another.

The name for these structures in food processing is, of course, Recipe. So after a lot of discussion, that's the name we ended up with here.

Recipes are also recursive structures. In other words, if an input component has a recipe itself, that recipe can be incorporated into its parent, so you can view a processing tree from parents through children unto many generations.  

For example:

![xbill example](https://raw.github.com/valnet/valuenetwork/master/valuenetwork/site_media/media/photos/xbill2.png)

Recipes can also extend into other networks and organizations to provide a structure for whole supply chains.

For planning, a [dependent demand explosion algorithm](http://hillside.net/plop/plop97/Proceedings/haugen.pdf) reads the recipe and creates production schedules with material, labor and equipment requirements.
