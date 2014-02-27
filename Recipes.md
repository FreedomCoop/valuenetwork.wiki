Recipes are intended to contain all the information required to manufacture a product.

They are combinations of bills of material, processing instructions (routings), other inputs like labor and equipment requirements, and possible suppliers for the inputs.

They are also recursive structures. In other words, if an input component has a recipe itself, that recipe can be incorporated into its parent, so you can view a processing tree from parents through children unto many generations.  

For example:

![xbill example](https://raw.github.com/valnet/valuenetwork/master/valuenetwork/site_media/media/photos/xbill2.png)

Recipes can also extend into other networks and organizations to provide a structure for whole supply chains.

For planning, a [dependent demand explosion algorithm](http://hillside.net/plop/plop97/Proceedings/haugen.pdf) reads the recipe and creates production schedules with material, labor and equipment requirements.

## To create Recipe

First, create or select an output resource type.

Next, add a process type to create the output resource type.

Then, create inputs: materials, labor, equipment, etc.

For each input, create either a source or a process type.

If the input is labor, the source will be who can perform the required labor.

If the input is material, the source will be who can you get it from.

If it's a process type, restart from the top.