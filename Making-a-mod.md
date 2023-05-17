* ## So you've decided you want to make your own mod? Great decision! Here's an introductory guide to modding with JaLoader.

# Baby steps
First of all, make sure you have JaLoader installed so you can test your mod instead of blindly coding. You can download the latest release from [here](https://github.com/theLeaxx/JaLoader/releases/latest).

To install it, run the JaPatcher executable, select your game folder & desired mod folder, then click on Install. 

If everything goes well, it should look like this:

![image](https://github.com/theLeaxx/JaLoader/assets/101940826/f854c06c-09ab-4e36-9676-fd61a0695b39)

(it even has auto dark-mode for all you night owls out there!)

# We're getting to the coding part soon, I promise
Whether you're using Visual Studio or Rider or anything else, it doesn't matter much. I use Visual Studio, so this guide will be based around it.

Now, you have 2 ways of creating your project:
1. (Visual Studio only) You can download the provided VS template from [here](https://github.com/theLeaxx/JaLoader/releases/latest), install it then create a new project based on that, or;
2. Create a new project, based on "Class Library (.NET Framework)" and make sure to use .NET Framework 3.5

Either way, you should now have a project ready for coding. However, as is usual with modding, you're not *actually* ready yet. You need to add references to a few DLL's. Here's how to do that in Visual Studio:

1. Find the Solution Explorer and right-click on "References" then click on "Add Reference"

![image](https://github.com/theLeaxx/JaLoader/assets/101940826/12ff05a7-2350-44e4-9409-0bcb425e639c)

2. Click on "Browse", then navigate to your Jalopy installation, then go into Jalopy_Data, and then finally in Managed

![image](https://github.com/theLeaxx/JaLoader/assets/101940826/7fa98a4f-e989-4f6e-a230-8347060a3a38)

3. Hold CTRL and select `JaLoader.dll`, `Assembly-CSharp.dll`, `UnityEngine.dll`, `UnityEngine.CoreModule.dll` to begin with, then click Add and then OK

4. If you used the template, you are now ready to start writing whatever your imagination desires. If not, you'll have to write these and fill them 
in appropriately:

![image](https://github.com/theLeaxx/JaLoader/assets/101940826/23c0900e-25ea-454a-add1-7ec0bf7279b9)

## You're now a certified Jalopy modder! Go wild and write whatever your want! (or just go to the next wiki page)
