In this tutorial, we'll be learning how to draw textures with TrippyGL using a simple tool: the `TextureBatcher`.

This tutorial is based on the [the previous tutorial on how to open a window](https://github.com/SilkCommunity/TrippyGL/wiki/Getting-Started:-Opening-a-Window), so if you haven't done that or don't know how to open a window, check that out first.

# Creating a `Texture2D`
There are multiple texture types in TrippyGL, such as `Texture1D`, `Texture3D`, and `TextureCubemap`. The `TextureBatcher` however only works with `Texture2D`, which is the one we will be focusing on.

The `Texture2D` class holds a single constructor;
```cs
public Texture2D(GraphicsDevice graphicsDevice, uint width, uint height, bool generateMipmaps = false, uint samples = 0, TextureImageFormat imageFormat = TextureImageFormat.Color4b)
```
So you can easily create a 2-by-2 texture and fill it up with pixel data like so:
```cs
Texture2D myTexture = new Texture2D(graphicsDevice, 2, 2);
myTexture.SetData<Color4b>(new Color4b[] { Color4b.Red, Color4b.Green, Color4b.Blue, Color4b.Coral });
// Don't forget to call myTexture.Dispose() once you're done using it!!
```

However, what if you want to load a `Texture2D` from an image file on disk? Loading and decoding JPEG or PNG images gets quite complicated, so the [TrippyGL.ImageSharp package](https://nuget.org/packages/TrippyGL.ImageSharp) provides extension methods for setting setting texture data from a [SixLabors.ImageSharp](https://nuget.org/packages/SixLabors.ImageSharp) image.