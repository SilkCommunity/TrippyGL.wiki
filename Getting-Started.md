In this tutorial, we'll learn how to open a window and prepare it for use with TrippyGL.

We're gonna start by creating a simple C# Console App. I'll be using Visual Studio 2019. Install into this project the latest version of the following NuGet packages:

- [TrippyGL](https://nuget.org/packages/TrippyGL) (1.X)
- [Silk.NET.OpenGL](https://nuget.org/packages/Silk.NET.OpenGL) (2.X)
- [Silk.NET.Windowing](https://nuget.org/packages/Silk.NET.Windowing) (2.X)

TrippyGL itself doesn't provide windowing, but instead is built atop the [Silk.NET](https://github.com/dotnet/Silk.NET) library, which provides the bindings to the OpenGL API and things like windowing and input.