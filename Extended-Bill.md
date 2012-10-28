The Extended Bill of Manufacturing and Procurement is intended to contain all the information required to manufacture a product.

It is a combination of bills of material, processing instructions (routings), other inputs like labor and equipment requirements, and possible suppliers for the inputs.

It is also a recursive structure. In other words, if an input component has an extended bill itself, that extended bill can be incorporated into its parent, so you can view a processing tree from parents through children unto many generations.  

For example:

![xbill example](https://raw.github.com/bhaugen/valuenetwork/master/valuenetwork/site_media/media/photos/xbill2.png)

Extended bills can also extend into other networks and organizations to provide a structure for whole supply chains.

For planning, a [dependent demand](http://hillside.net/plop/plop97/Proceedings/haugen.pdf) explosion algorithm reads the extended bill and creates production schedules with material, labor and equipment requirements.