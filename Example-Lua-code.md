## Example of interaction with the Unity scene
```lua
-- Since all Lua variables are global by default, it is not necessary
-- to explicitly define your variables like this.
beepSound = nil
coolCube = nil
light = nil
-- It is however good for your sanity when your project gets bigger
-- as you can see at a glance see the variables available to you
-- instead of going to Mordor and back to find where they're defined.

function OnEnable()
    -- transform.Find() is useful for getting references to GameObjects and transforms.
    -- Read about how it works: https://docs.unity3d.com/ScriptReference/Transform.Find.html
    coolCube = transform.Find("Cool Cube")
    coolCube.parent = nil

    -- Unlike in Unity, all methods for getting components in Ultrakit's Lua
    -- use the string name of the component for the argument.
    beepSound = transform.Find("activationSound").GetComponent("AudioSource")
    light = transform.Find("model/light").GetComponent("Light")

    beepSound.Play()

    trailRenderer = coolCube.GetComponentInChildren("TrailRenderer")
    if trailRenderer then
        trailRenderer.enabled = false
    end
end

function Update(deltatime)
    if Player.rigidbody.velocity.magnitude > 10 then
        light.intensity = 5
        light.color = Color.__new(1, 0.3, 0.5)
        Player.styleHUD.AddPoints(300, "<color=red>GOING FAST</color>")
    else
        light.intensity = 2.5
        light.color = Color.green
    end

    coolCube.position = coolCube.position + Vector3.__new(0, deltatime, 0)

    -- print() prints to the BepInEx console. Don't forget to enable it
    -- at (your Ultrakill directory)/BepInEx/config/BepInEx.cfg,
    --under the [Logging.Console] section
    print(coolCube.gameObject.name .. " is the real king!")
end
```
In this example the object hierarchy would look like this:   
![Object hierarchy](https://cdn.discordapp.com/attachments/878296767974748170/889180388306604042/unknown.png)    
Where "Addon root" is the object in which Lua script runs.
## Make an enemy explode by clicking on it
```lua
fireBind = Input.Bind {
    Key = Keybinds.Fire1
}

function OnEnable()
end

enemyLayerMask = Physics.CreateLayerMask("EnemyTrigger")
-- This could also be represented as enemyLayerMask = 4096, which is an integer representation of the layer 12.
-- Read more about Ultrakill's Layers in the "Layers" page.
function Update(deltatime)
    if fireBind.wasPressedThisFrame then
        -- For information on what types and methods Ultrakit's Lua scripts can access, refer to the wiki page
        -- "Exposed types and notes on mod development"
        hitcastResult =
            Physics.Raycast(
            Player.head.position + Player.head.forward,
            Player.head.forward,
            Mathf.infinity,
            enemyLayerMask
        )

        -- HitcastResult's properties are: point, normal, transform, gameObject, enemy, projectile.
        -- The last two refer to Ultrakill's own classes of the respective names
        if hitcastResult.enemy ~= nil then
            hitcastResult.enemy.Explode()
        end
    end
end

function OnDisable()
end
```

![The Instaggiber in action](https://cdn.discordapp.com/attachments/878296767974748170/889084205164797962/instagibber.gif)