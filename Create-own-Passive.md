Absolutely! Here’s a detailed guide for creating your own passive effect for the **Status Effect Framework (SEF)**, formatted in Markdown for your Wiki. This includes an explanation of each field in the `PassiveTemplate` and provides examples.

---

## 🌟 **Creating Your Own Passive Effect**

A passive effect is a type of effect that automatically applies to a player or entity without requiring explicit activation. To create a custom passive effect in the **Status Effect Framework (SEF)**, you need to define a template with various properties and behaviors. Below is a comprehensive guide on how to configure a passive effect.

### 📜 **PassiveTemplate Breakdown**

```lua
PassiveTemplate = { 
    Name = "", -- Own name of your passive. If not provided, SEF will use ID as name for your passive and split ID into words. For Ex: MyPassive => My Passive
    Icon = "SEF_Icons/warning.png", -- Icon on HUD
    Desc = "", -- Description of your passive. Can be turned into a function that returns string.format() for dynamic description
    Stackable = true, -- If your passive can obtain stacks
    StackName = "", -- Optional name for your stacks
    Effect = function(ent) end, -- Effect on entity/player, function can be expanded by additional arguments
    ClientHooks = {
        {
            HookType = "",
            HookFunction = function() end
        }
    }, -- Client Hooks
    ServerHooks = {
        {
            HookType = "",
            HookFunction = function() end
        }
    } -- Server Hooks
}
```

### 🔍 **Field Explanations**

1. **`Name`**:
   - *Description*: The name of your passive effect. If omitted, SEF will automatically generate a name based on the ID, splitting it into words (e.g., "MyEffect" becomes "My Effect").
   - *Example*: `"Regeneration"` or `"Eagle Eye"`

2. **`Icon`**:
   - *Description*: Path to the icon image used for displaying the passive effect on the HUD and other interfaces.
   - *Example*: `"SEF_Icons/regen.png"`

3. **`Desc`**:
   - *Description*: A description of the passive effect. This can be a static string or a function that provides a dynamic description based on parameters.
   - *Example*: `"Grants health regeneration over time."` or a function like `function(amount) return string.format("Restores %d health every second.", amount) end`

4. **`Stackable`**:
   - *Description*: Determines whether the passive effect can accumulate multiple stacks. Set to `true` or `false`.
   - *Example*: `false`

5. **`StackName`**:
   - *Description*: An optional name for the stacks of the effect, if applicable.
   - *Example*: `"Regeneration Stacks"`

6. **`Effect`**:
   - *Description*: A function that defines the main effect of the passive ability. This function is called periodically.
   - *Example*: `function(ent) ent:SetHealth(ent:GetHealth() + 1) end`

7. **`ClientHooks`**:
   - *Description*: A table of client-side hooks for modifying client behavior related to the passive effect.
   - *Example*:
     ```lua
     ClientHooks = {
         {
             HookType = "HUDPaint",
             HookFunction = function()
                 -- Custom HUD drawing for the passive effect
             end
         }
     }
     ```

8. **`ServerHooks`**:
   - *Description*: A table of server-side hooks for modifying server behavior related to the passive effect.
   - *Example*:
     ```lua
     ServerHooks = {
         {
             HookType = "PlayerSpawn",
             HookFunction = function(ply)
                 -- Code to apply passive effect when the player spawns
             end
         }
     }
     ```

### 📚 **Examples**

#### **Example 1: Creating an Iron Skin Passive**
(This Passive is in base passives. You don't need to create it.)

```lua
PassiveEffects.IronSkin = {
        Icon = "SEF_Icons/endurance.png",
        Desc = "Received damage is reduced by 20%.",
        ServerHooks = {
            {
                HookType = "EntityTakeDamage",
                HookFunction = function(target, dmginfo)
                    if target and target:HavePassive("IronSkin") then
                        dmginfo:ScaleDamage(0.8)
                        target:EmitSound("phx/epicmetal_hard.wav", 110, math.random(75, 125), 1)
                    end
                end
            }
        }
    }
```

#### **Example 2: Creating an Fireborn Passive**
(This Passive is in base passives. You don't need to create it.)
```lua
PassiveEffects.Fireborn = {
        Icon = "SEF_Icons/bloodlust.png",
        Desc = "You are immune to Fire Damage and it also heals you.",
        ServerHooks = {
            {
                HookType = "EntityTakeDamage",
                HookFunction = function(target, dmginfo)
                    if target:IsPlayer() and target:HavePassive("Fireborn") then
                        if dmginfo:IsDamageType(DMG_BURN) then
                            local healAmount = dmginfo:GetDamage()
                            dmginfo:ScaleDamage(0)
                            if healAmount > 0 then
                                target:SetHealth(math.min(target:Health() + healAmount, target:GetMaxHealth()))
                                target:EmitSound("npc/headcrab_poison/ph_rattle1.wav", 110, math.random(75, 125), 1)
                            end
                        end
                    end
                end
            }
        }
    }
```

### 📝 **Summary**

Creating a passive effect in SEF involves defining various properties and functions to control its behavior and appearance. Use the `PassiveTemplate` and the provided examples to guide you in implementing custom passive effects that enhance gameplay and add variety to your server.

For more information and advanced configurations, consult the SEF documentation or seek help on "Issues" tab.

---