`void OnPostprocessModel(GameObject g)`
--------
At this stage, GameObject(g) is a temporary object.So if you Instantiate<>() an object from g, it will lose the track of reference object.

USE BELLOW INSTEAD:

`static void OnPostprocessAllAssets(string[] importedAssets, string[] deletedAssets, string[] movedAssets, string[] movedFromAssetPaths)`