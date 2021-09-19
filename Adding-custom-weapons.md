**NOTE:** Make sure you have created an addon as per the previous page before following these instructions!

## Registering a custom weapon
Registering a custom weapon is very simple.
1) Inside your addons' content folder, right click > ULTRAKIT > New Weapon.
2) Fill in the fields of the weapon object, up to Variants.

In ULTRAKIT, a Weapon is simply a collection of its variants. These variants are just prefabs, which are enabled/disabled when the weapon is equipped/unequipped. Therefore, to have a functioning weapon, we need to create the variants.

## Setting up the camera
Before creating our variant, we need a way to preview what it will look like in-game.
1) Your unity scene should have a Main Camera object inside it. Select this camera and ensure that its position is set to 0, 0, 0.
2) Set the cameras' FOV Axis to Vertical, and FOV to 90.

Now, when you are ready to preview your weapon, click on the 'Game' tab towards the top of the window. You may want to save the scene (CTRL + S) after doing this step.

## Creating a variant prefab
We are going to create a simple cube weapon as a demonstration.
1) In the unity Hierarchy, right click on an empty space > Create > Empty GameObject. This will contain your weapon model, as well as any other GameObjects that the weapon script will need to access
2) Ensure that this empty GameObject is set to the same position as the Main Camera. (0, 0, 0 if you were following the previous section.) 
3) Add your weapon model to this empty GameObject. (In this case, right click on an empty space in the Hierarchy > Create > Cube).
4) Disable any colliders that may be on the weapon model.
5) Open the Game view, and position the weapon model into a suitable position.

This is our variant fully created. Now, we simply need to add it to our Weapon.
1) Rename the parent gameobject of your variant. This name will be used to display the variant in the shop.
2) Drag this newly-renamed parent object from the scene Hierarchy into your addons' content folder. This will create a prefab asset.
3) Increase the 'Size' of the Variants list on the weapon asset you created earlier. Drag the variant prefab into the newly created slot.

And thats done! If you export your mod and load it into the game, there should be a newly created Cube weapon!

## Adding some code
1) Add a UKScript component to the weapon and create a new Lua file inside your addon's folder. 
2) Drag the Lua file into the 'source code' slot in the component.
3) Add this to the Lua file to this:
```lua
fireBind = Input.Bind{
  Key = Keybinds.Fire1
}

function OnEnable()

end

function Update(deltatime)
  if fireBind.wasPressedThisFrame then
    rb = AssetDatabase.Create("RevolverBeam")
    rb.transform.position = Player.head.position
    rb.transform.rotation = Player.head.rotation
  end
end

function OnDisable()

end
```
You should now have a weapon that fires revolver beams.
Continue reading further on the next wiki page, [Exposed types and notes on mod development](https://github.com/Dazegambler/UltraKit/wiki/Exposed-types-and-notes-on-mod-development).