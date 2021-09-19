There is no proper documentation for UltraKit as of now. Currently knowledge of Unity scripting is essential as the interactions between one's Lua code and the game (as in the Unity scene) happen with little to no abstraction. Using the [UnityExplorer](https://github.com/sinai-dev/UnityExplorer) program to see how objects in the game are laid out may prove advantageous when implementing more complex functionality for your mods.

**This page is more of a reference than a beginner's guide. To see how to utilize these in practice, refer to the [Example Lua code](https://github.com/Dazegambler/UltraKit/wiki/Example-Lua-code) page.**

## Types that are fully exposed and usable by Lua:

This is a list of the classes that can be accessed by Lua code. It is possible for this list to be out of date, as new types are being added into UltraKit with a rapid pace. All of the types usable by Lua are defined in the [ULTRAKIT.Lua/API/ directory](https://github.com/Dazegambler/UltraKit/tree/main/ULTRAKIT.Lua/API). UKLuaAPI.cs contains all non-proxy, fully exposed types.

**Note:** _(p)_ denotes a proxy class. Proxy classes may not have every function and property exposed, or has altered function signatures for Lua combability reasons. 
For proxy classes it is recommended to read the files yourself and see if they can provide what you need. For example, to find out how Raycasts work one should use the search function in this repository to find the definition for Raycasts in the appropriate file (in this case UKStaticPhysics.cs).

Ultrakit's own classes:
* Player _(p)_
    * A very important class - more information on the bottom of the page [(or click here)](#playernote).

Exposed Ultrakill classes:
* NewMovement
* StyleHUD
* ScanningStuff
* Enemy _(p)_
* CameraController _(p)_
* Projectile _(p)_
* The types and methods of the non-proxy Ultrakill classes can be found by decompiling Ultrakill's Assembly-CSharp.dll file.

MonoBehaviour functions:
* `Start()`
* `Update(float deltatime)`
* `LateUpdate(float deltatime)`
* `FixedUpdate()`
* `OnEnable()`
* `OnDisable()`
* `OnDestroy()`
* `OnCollisionEnter(Collision other)`
* `OnCollisionStay(Collision other)`
* `OnCollisionExit(Collision other)`
* `OnTriggerEnter(Collider other)`
* `OnTriggerStay(Collider other)`
* `OnTriggerExit(Collider other)`

Exposed Unity classes:
* Camera
* Texture2D
* Sprite
* Collision
* ParticleSystem
* SpriteRenderer
* TrailRenderer
* MeshRenderer
* LineRenderer
* RenderTexture
* AnimationCurve
* Animator _(p)_
* AudioSource _(p)_
* Collider _(p)_
* Light _(p)_
* MeshFilter _(p)_
* Rigidbody _(p)_
* Transform _(p)_
* Component _(p)_
* GameObject _(p)_
* Object _(p)_
* AssetDatabase _(p)_
* GameObject _(p)_
* Input _(p)_
* Physics _(p)_
* Random _(p)_
* Time _(p)_

Exposed Unity structs/enums:
* Vector3
* Vector2
* Quaternion
* Color
* Mathf
* Bounds
* ParticleSystem.EmissionModule
* SpriteDrawMode
* SpriteTileMode
* SpriteMaskInteraction
* SpriteSortPoint

## Note on the Player class <a name="playernote"></a>
The Player static refers to the player instance. Its public properties and methods are:
* `Transform head`
* `Transform body`
* `Rigidbody rigidbody`
* `CameraController camera`
* `NewMovement movement`
* `StyleHUD styleHUD`
* `ScanningStuff scanningStuff`
* `bool canSwitchWeapon`
* `void CameraShake(float amount)` (same as using `Player.camera.CameraShake(float amount)`)