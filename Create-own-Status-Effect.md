Certainly! Below is a detailed guide on creating your own status effect for the **Status Effect Framework (SEF)**. The guide includes explanations of each field in the template, along with examples of how to use them.

---

## 🌟 **Creating Your Own Status Effect**

To create a custom status effect for the **Status Effect Framework (SEF)**, you'll need to define a template that specifies various properties and behaviors of the effect. Here's a breakdown of the template and how to use it.

### 📜 **Template Breakdown**

```lua
Template = { 
    Name = "", -- Own name of your effect. If not provided, SEF will use ID as name for your effect and split ID into words. For Ex: MyEffect => My Effect
    Icon = "SEF_Icons/warning.png", -- Icon on HUD and displays
    Desc = "", -- Description of your effect. Can be turned into a function that returns string.format() for dynamic description
    Type = "DEBUFF", -- Type: BUFF or DEBUFF
    Stackable = true, -- If your effect can obtain stacks
    StackName = "", -- Optional name for your stacks
    EffectBegin = function(ent) end, -- Effect on entity/player, function can be expanded by additional arguments, CALLED ONCE ON BEGINNING
    Effect = function(ent, time) end, -- Effect on entity/player, function can be expanded by additional arguments
    EffectEnd = function(ent) end, -- Effect on entity/player, function can be expanded by additional arguments, CALLED ONCE ON END
    DisplayFunction = function(ent) end, -- This is clientsided function, allowing all clients to display anykind of particles or system for your effect. It will be executed only on entities having this effect.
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
   - *Description*: The name of your effect. If not provided, SEF will automatically generate a name based on the ID, splitting it into words (e.g., "MyEffect" becomes "My Effect").
   - *Example*: `"Burning"` or `"Frostbite"`

2. **`Icon`**: 
   - *Description*: Path to the icon image that will be displayed on the HUD and other interfaces.
   - *Example*: `"SEF_Icons/fire.png"`

3. **`Desc`**: 
   - *Description*: A description of the effect. This can be a static string or a function that returns a dynamic string based on parameters.
   - *Example*: `"This effect burns the target, causing damage over time."` or a function like `function(amount) return string.format("Burns for %d damage over time.", amount) end`

4. **`Type`**: 
   - *Description*: Specifies if the effect is a buff or a debuff. Use `"BUFF"` for positive effects or `"DEBUFF"` for negative effects.
   - *Example*: `"DEBUFF"`

5. **`Stackable`**: 
   - *Description*: Determines if the effect can accumulate stacks. Set to `true` or `false`.
   - *Example*: `true`

6. **`StackName`**: 
   - *Description*: An optional name for the stacks of the effect.
   - *Example*: `"Burning Stacks"`

7. **`EffectBegin`**: 
   - *Description*: A function that is called once when the effect begins. You can add additional arguments as needed.
   - *Example*: `function(ent) print(ent:GetName() .. " is now burning!") end`

8. **`Effect`**: 
   - *Description*: The main function of the effect that is continuously applied during its duration. Additional arguments can be added.
   - *Example*: `function(ent, time) ent:TakeDamage(5 * time) end` (where `time` is the time elapsed)

9. **`EffectEnd`**: 
   - *Description*: A function that is called once when the effect ends. You can add additional arguments as needed.
   - *Example*: `function(ent) print(ent:GetName() .. " is no longer burning.") end`

10. **`ClientHooks`**:
    - *Description*: A table of client-side hooks that can be used to modify client behavior related to the effect.
    - *Example*:
      ```lua
      ClientHooks = {
          {
              HookType = "HUDPaint",
              HookFunction = function()
                  -- Code to draw custom HUD elements
              end
          }
      }
      ```

11. **`ServerHooks`**:
    - *Description*: A table of server-side hooks that can be used to modify server behavior related to the effect.
    - *Example*:
      ```lua
      ServerHooks = {
          {
              HookType = "PlayerDeath",
              HookFunction = function(victim, inflictor, attacker)
                  -- Code to handle player death with the effect
              end
          }
      }
      ```

---

### 📚 **Examples**

#### **Example 1: Creating a Healing Effect**
(This effect is included in base effects. You don't need to create it once again.)

```lua
Healing = {
        Icon = "SEF_Icons/health-normal.png",
        Type = "BUFF",
        Desc = function(healamount, delay)
            if delay == nil then
                return string.format("You are regenerating %d HP each 0.3 sec.", healamount)
            else
                return string.format("You are regenerating %d HP each %g sec.", healamount, delay)
            end
        end,
        Effect = function(ent, time, healamount, delay)
            local TimeLeft = ent:GetTimeLeft("Healing")
            local HealDelay = delay

            if HealDelay == nil then HealDelay = 0.3 end

            if TimeLeft > 0.1 then
                if not ent.HealingEffectDelay then
                    ent.HealingEffectDelay  = CurTime()
                end
                if CurTime() >= ent.HealingEffectDelay  then
                    ent:SetHealth(math.min(ent:Health() + healamount, ent:GetMaxHealth()))
                    ent.HealingEffectDelay = CurTime() + HealDelay
                end
            end
        end
    }
```

#### **Example 2: Creating a Temporary Shield Buff**
(This effect is included in base effects. You don't need to create it once again.)

```lua
StatusEffects.TempShield = {
        Name = "Temporary Shield",
        Icon = "SEF_Icons/shieldcomb.png", 
        Desc = function(amount, max)
           return string.format("Temporary Shield negates 100%% of received damage. \n If Temporary Shield stacks reach 0, Effect expires \n Damage above Shield stacks are transfered to health. \n Buff Shield: %g \n Current Shield: %g", max, amount) 
        end,
        Type = "BUFF",
        Stackable = true,
        StackName = "AHP",
        EffectBegin = function(ent, amount)
            ent:SetSEFStacks("TempShield", amount)
        end,
        Effect = function(ent) end,
        EffectEnd = function(ent)
            ent:ResetSEFStacks("TempShield")
        end,
        ClientHooks = {},
        ServerHooks = {
            {
                HookType = "EntityTakeDamage",
                HookFunction = function(ent, dmg, taken)
                    local shieldStacks = ent:GetSEFStacks("TempShield")
                    if shieldStacks and shieldStacks > 0 then
                        local damage = dmg:GetDamage()

                        local effectData = EffectData()
                        effectData:SetEntity(ent)
                        effectData:SetScale(1)
                        effectData:SetMagnitude(4)
                        util.Effect("TeslaHitboxes", effectData)

                        if damage > shieldStacks then
                            local remainingDamage = damage - shieldStacks
    
                            ent:RemoveSEFStacks("TempShield", shieldStacks)

                            ent:RemoveEffect("TempShield")
    
                            dmg:SetDamage(remainingDamage)
                        else
                            ent:RemoveSEFStacks("TempShield", damage)

                            local impactSounds = {
                                "physics/metal/metal_computer_impact_bullet1.wav",
                                "physics/metal/metal_computer_impact_bullet2.wav",
                                "physics/metal/metal_computer_impact_bullet3.wav"
                            }
                            local randomSound = impactSounds[math.random(#impactSounds)]
                            EmitSound(randomSound, ent:GetPos(), 0, CHAN_AUTO, 1, 100)

                            dmg:SetDamage(0)
    
                            if ent:GetSEFStacks("TempShield") <= 0 then
                                ent:SoftRemoveEffect("TempShield")
                            end
                        end

                        if ent:GetSEFStacks("TempShield") <= 0 then
                            ent:EmitSound("hl1/fvox/armor_gone.wav")
                        end
                    end
                end,
            }
        }
    }
```

### 📝 **Summary**

When creating a status effect for SEF, you'll need to define various properties and functions to control its behavior. Use the template and examples provided to guide you in creating custom effects that enhance gameplay and add depth to your server.

For more details, refer to the SEF documentation or seek assistance in "Issues" tab.

---