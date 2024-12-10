# Introduction
So you've decided you want to make your own mod? Great decision! This guide will help you get started with modding using JaLoader.

# Installation
Firstly, make sure you have JaLoader installed to test your mod while coding it. Follow the installation steps [here](https://github.com/theLeaxx/JaLoader/wiki/Installing-JaLoader-via-JaPatcher) or [here](https://github.com/theLeaxx/JaLoader/wiki/Installing-JaLoader-manually).

# Setting Up Your Project
Regardless of whether you're using Visual Studio, Rider, or any other IDE, you have two ways of creating your project:

**1. Using Provided Templates**

* Install templates from [here](https://github.com/theLeaxx/JaLoader/wiki/Templates).
* Create a new project in Visual Studio or Rider based on these templates.

**2. Creating the Project**
* If you're using the templates, create a new project based on the `JaLoader Mod Template` template
* If not using the templates, create a new empty project based on `Class Library (.NET Framework)` for Visual Studio or `.NET Framework - Class Library` for Rider.
* **Make sure to use .NET Framework 3.5!**

# Managing References
If you opted not to use the provided templates or your game is not installed in the default `C:\Program Files (x86)\Steam\steamapps\common\Jalopy`, you will need to manually add references to your project and include specific namespaces in your code. Follow these steps:

## For Visual Studio
1. Find the Solution Explorer and right-click on "**References**" then click on "**Add Reference**"

![image](https://github.com/theLeaxx/JaLoader/assets/101940826/12ff05a7-2350-44e4-9409-0bcb425e639c)

2. Click on "**Browse**", then navigate to your Jalopy installation, then go into **Jalopy_Data**, and then finally in **Managed**

![image](https://github.com/theLeaxx/JaLoader/assets/101940826/7fa98a4f-e989-4f6e-a230-8347060a3a38)

3. Hold CTRL and select `JaLoader.dll`, `Assembly-CSharp.dll`, `Theraot.Core.dll`, `UnityEngine.CoreModule.dll` to begin with, then click **Add** and then **OK**

## For Rider

1. Find the Explorer, right-click on an empty space or on "Dependencies", then click on "Reference"

![image](https://github.com/theLeaxx/JaLoader/assets/101940826/073c64e0-62e1-484d-abac-1d6eb9df1d5e)

2. Click on "Add From...", then navigate to your Jalopy installation, then go into **Jalopy_Data**, and then finally in **Managed**

![image](https://github.com/theLeaxx/JaLoader/assets/101940826/96091792-6642-4c6d-aec0-482d596bc3a6)

3. Hold CTRL and select `JaLoader.dll`, `Assembly-CSharp.dll`, `Monomod.Backports.dll`, `UnityEngine.CoreModule.dll` to begin with, then click **Open**.

# Code primer & namespace inclusions
If you used the template, these steps are unnecessary. Otherwise, you will need to write the code below and also add the following namespaces:

![image](https://github.com/theLeaxx/JaLoader/assets/101940826/daebd88f-d648-4874-b086-0780b85d2053)

```csharp
using JaLoader;
using System.Collections.Generic;
using UnityEngine;
```

# Final steps
You'll now need to:
* fill in all the required variables (ModID, ModName, ModAuthor, ModVersion (ModDescription & GitHubLink are optional))
* adjust WhenToInit, Dependencies and UseAssets to your specific use-case and you're done!

# You're done! I suggest you move on to the [next](https://github.com/theLeaxx/JaLoader/wiki/Versioning-your-mod) page now.