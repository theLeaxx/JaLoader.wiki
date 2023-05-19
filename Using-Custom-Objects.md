## Let's face it: no matter how much you love this game, it does get pretty boring eventually, carrying the same items over and over again. If only there was a solution-

# Have you loaded your assets first?
If not, follow [this](https://github.com/theLeaxx/JaLoader/wiki/Loading-Custom-Assets) guide.

### After you *instantiated* your object in the `CustomObjectsRegistration` method, you can move on to the next step.

# Making it work
If you just want a normal object that you can find in stores, crates, and so on, you can do:

![image](https://github.com/theLeaxx/JaLoader/assets/101940826/948d53a9-323b-4b29-8264-68d99757452b)

The arguments are:
* The GameObject you want to make usable
* The name of the object
* The description of the object
* The price of the object
* The weight of the object
* Should this object be findable in crates?
* Should this object be buyable from stores?

You *may* also need to adjust how the object sits in the trunk & when you're holding it. You can use these two functions:

![image](https://github.com/theLeaxx/JaLoader/assets/101940826/7054ce63-bd37-4c64-aff0-d1c79465884c)

The first Vector3 in `AdjustCustomObjectPosition` represents the throw rotation (when you drop the object from your hands, should it be rotated?), meanwhile the second one represents the position of the object *while* you're holding it (useful if it's clipping through the camera or it's just in an awkward position)

For `AdjustCustomObjectTrunkPosition` it's a bit different; The first vector represents the position of the object in the trunk, the second one its rotation and the third one its dimensions (DON'T USE `transform.localScale` HERE). You can find a list of recommended values that some of the in-game objects use [here](https://github.com/theLeaxx/JaLoader/wiki/Custom-Objects-Position).

After this step, you need to register it in the `CustomObjectsManager`, doing this:

![image](https://github.com/theLeaxx/JaLoader/assets/101940826/45f8a9ed-ba2a-4ed0-92b5-0e2c17f2ea8f)

, where `obj` is the GameObject you want to register and `JMLEngine` is the object's internal ID.

## If you want to make a custom engine part, you can now go [here](https://github.com/theLeaxx/JaLoader/wiki/Using-Custom-Engine-Parts) to check out how.

# How do I use it in-game now?

If you made it findable in crates or buyable in stores, you should find it there.
If you just want to spawn it in manually, you can use:

![image](https://github.com/theLeaxx/JaLoader/assets/101940826/43067102-0952-40e7-9a89-7465b455bb54)

This will spawn the custom object with id `JMLEngine` right next to the player if the "1" key is pressed.

If everything goes well, you should now have your custom object all up and working!

![image](https://github.com/theLeaxx/JaLoader/assets/101940826/9fd0dfe4-df5c-46a3-bacc-9c90563a2001)
