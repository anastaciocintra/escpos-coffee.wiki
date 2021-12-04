

# Requirements
* one image.
* one Bitonal implementation algorithm to define the dithering.
* one ImageWrapperInterface implementation to determine the command set to be used.

## The image 
One regular image (png, jpg...)


## The Bitonal  implementation algorithm
We have two buitin implementation for this:

BitonalThreshold:

![output](../blob/master/sample_images/threshould.png?raw=true "output")
```java
// using bitonal threshold for dithering
Bitonal algorithm = new BitonalThreshold(); 
```

BitonalOrderedDither:

![output](../blob/master/sample_images/ordered_dither.png?raw=true "output")

```java
Bitonal algorithm = new BitonalOrderedDither();
```

[Dithering sample](https://github.com/anastaciocintra/escpos-coffee-samples/blob/master/usual/dithering/src/main/java/DitheringSample.java)

## The ImageWrapperInterface implementation

### RasterBitImageWrapper
This implementation of ImageWrapperInterface uses esc/pos sequence: "GS 'v' '0'"

```java
RasterBitImageWrapper imageWrapper = new RasterBitImageWrapper();
```
[sample RasterBitImageWrapper](https://github.com/anastaciocintra/escpos-coffee-samples/blob/master/usual/raster-image/src/main/java/RasterImageSample.java)


###  GraphicsImageWrapper
This implementation of ImageWrapperInterface uses esc/pos sequence: "GS(L"

```java
GraphicsImageWrapper imageWrapper = new GraphicsImageWrapper();
```
[sample GraphicsImageWrapper](https://github.com/anastaciocintra/escpos-coffee-samples/blob/master/usual/graphics-image/src/main/java/GraphicsImageSample.java)

###  BitImageWrapper
This implementation of ImageWrapperInterface uses esc/pos sequence: "ESC '*'"

```java
BitImageWrapper imageWrapper = new BitImageWrapper();
```
[sample BitImageWrapper](https://github.com/anastaciocintra/escpos-coffee-samples/blob/master/usual/bitimage/src/main/java/BitImageSample.java)

As you can see, we have three implementation, but wich one is the best choice?
To answer this you need to know about your printer cababilities and what of this works better for you, you can test printer speed and quality of the printed image. Personally, my preference of use is RasterBitImageWrapper, then GraphicsImageWrapper and than BitImageWrapper.
Besides this, not every printer recognizes all three standards and can print unexpected characters.



## extensive images
if you want to print ample(big) images like  longs jpg/pdf receipts, then take a look at [Slice image sample](https://github.com/anastaciocintra/escpos-coffee-samples/tree/master/miscellaneous/sliceimage) to see how to use the ImageHelper class
```java

        ImageHelper helper = new ImageHelper();
        Bitonal algorithm = new BitonalThreshold();
        GraphicsImageWrapper imageWrapper = new GraphicsImageWrapper();
        helper.write(escPos, new CoffeeImageImpl(image),imageWrapper,algorithm);

        escPos.feed(5).cut(EscPos.CutMode.FULL);
        escPos.close();
  
```







