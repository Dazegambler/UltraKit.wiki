Per courtesy of user NO LOAFING!#6794 on the Ultrakill Discord server.
```
collision layers (from 4-19-21)
(bitflag versions obtained with MsgN( bit.lshift(1, 9) ) in glua)

(1)		0: Default
(2)		1: TransparentFX
(4)		2: Ignore Raycast (used by the player and by LayerMaskDefaults that check for the player, unclear if also used by anything else)

(16)		4: Water
(32)		5: UI


(256)		8: Environment
(512)		9: Gib
(1024)		10: Limb (individual parts of small enemy, refers to any body part not just limbs)
(2048)		11: BigCorpse (individual parts of large enemy that can't be dashed/slid through; name comes from dead malface switching to this on death, but is also used by some living enemies)
(4096)		12: EnemyTrigger (capsule/etc. collider for entire enemy)
(8192)		13: AlwaysOnTop (seems to be used by stuff that renders as part of the viewmodel)
(16384)		14: Projectile
(32768)		15: Invincible (player switches to this collision layer when dashing or in iframes, switches back to 2 afterward, seems to prevent collision with projectiles and swingchecks)
(65536)		16: Invisible
(131072)	17: BrokenGlass (glass switches itself to this group after being broken, is not deleted)
(262144)	18: PlayerOnly
(524288)	19: Virtual Screen
(1048576)	20: GroundCheck (only seems to be used by player groundcheck, not npc groundcheck?)
(2097152)	21: EnemyWall
(4194304)	22: Item (seems to be used by holdable items when not held by player)
(8388608)	23: Explosion
(16777216)	24: Outdoors (a lot of collision checks use both this and 8 interchangably to mean the environment, purpose seems to be for outdoor lighting stuff)
(33554432)	25: Outdoors Non-solid (presumably non-solid stuff also using outdoor lighting)
(67108864)	26: Armor (non-damageable bits of hideous mass, also can't be dashed/slid through)
(134217728)	27: GibLit
```