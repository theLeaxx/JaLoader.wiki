## Well there, you decided to use custom assets in your mod. How do you do that?

# Assurance
Make you sure set `UseAssets` to true, like this:

![image](https://github.com/theLeaxx/JaLoader/assets/101940826/77406a8a-8e9e-48fe-9fa3-9ba0de44baaa)

We can now move on to loading the asset. (didn't think we would get there this quickly huh?)

# Actually loading the asset(s)
You can load assets like this:

![image](https://github.com/theLeaxx/JaLoader/assets/101940826/bd0a768a-e851-41c5-921b-7d174d9fcfc1)

, where the first `engine` is the file name, the second `engine` is the GameObject's name and `.unity3d` is the file's ending.

## Make sure to do this inside the `CustomObjectsRegistration` method. (also check out [this](https://github.com/theLeaxx/JaLoader/wiki/Using-Custom-Objects) page if you're planning on using it in-game)

You can then Instantiate your asset like this, at any point (you don't need to assign it to something):

![image](https://github.com/theLeaxx/JaLoader/assets/101940826/059c1dd4-4c6f-48c4-ba0b-91a2d4081ec7)



