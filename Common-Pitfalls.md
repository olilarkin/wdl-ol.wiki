## Adding/modifying image resources

One of the most common things people post about on the WDL Forum is how to add an image resource. Perhaps they tried and got an assertion when they try and run the plug-in or app. Something like:

`Assertion failed: (imgResourceFound), function LoadIBitmap...`

This basically means that the resource has not been found. Perhaps it didn't get included in the bundle (OSX) or baked into the binary (WIN) or perhaps it is there but was not referenced correctly in the source code.

**Here are some instructions about how to add an image:**

Let's assume our WDL-OL IPlug Project is called _MyNewPlugin_ and the image we want to add is called _cat.png_.

* Firstly, make sure your image is in PNG format. 
  By default WDL-OL IPlug only works with PNG files.

* Copy the PNG file to the IPlug Project's image resource folder e.g.

  IPlugEffect/Resources/img/image.png

* Now edit 

**Xcode3**

**Xcode4/5/6**


**Visual Studio**