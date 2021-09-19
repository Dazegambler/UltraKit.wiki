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