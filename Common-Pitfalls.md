## Adding/modifying image resources

One of the most common things people post about on the WDL Forum is how to add an image resource. Perhaps they tried and got an assertion when they try and run the plug-in or app. Something like:

`Assertion failed: (imgResourceFound), function LoadIBitmap...`

This basically means that the resource has not been found. Perhaps it didn't get included in the bundle (OSX) or baked into the binary (WIN) or perhaps it is there but was not referenced correctly in the source code.

***

**Here are some instructions about how to add an image:**

Let's assume our WDL-OL IPlug Project is called _MyNewPlugin_ and the image we want to add is called _cat.png_.

The WDL-OL IPlug Project should exist at the same level as WDL-OL/IPlugExamples/IPlugEffect. Personally I put all my IPlug projects in a folder called WDL-OL/Projects (which is ignored in the WDL-OL .gitignore file), so if I were to make a new project I would first use [the duplicate script](https://github.com/olilarkin/wdl-ol/blob/master/IPlugExamples/duplicate.py) to clone the IPlugEffect example and then I would move that folder into WDL-OL/Projects/MyNewPlugin. If you don't yet know about how to do this, it is explained in the [Examples.rtf](https://github.com/olilarkin/wdl-ol/blob/master/IPlugExamples/Examples.rtf) file.



* Firstly, make sure your image is in PNG format. 
  By default WDL-OL IPlug only works with PNG files.

* Copy the PNG file to the IPlug Project's image resource folder e.g.

  _WDL-OL/Projects/MyNewPlugin/Resources/img/cat.png_

* Now add a unique resource ID to _WDL-OL/Projects/MyNewPlugin/resource.h_

    // Unique IDs for each image resource.
    #define KNOB_ID 101
    #define CAT_ID 102

* Now add a reference to the file location to _WDL-OL/Projects/MyNewPlugin/resource.h_

    // Image resource locations for this plug.
    #define KNOB_FN "resources/img/knob.png"
    #define CAT_FN "resources/img/cat.png"

**Xcode3**

**Xcode4/5/6**


**Visual Studio**