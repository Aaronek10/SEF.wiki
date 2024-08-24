Poniżej znajdziesz strukturę dokumentacji dla Twojego addona **Status Effect Framework (SEF)** z podziałem na funkcje serwerowe i klienta, zgodnie z Twoimi wytycznymi.

---

# 📚 **Status Effect Framework (SEF) Documentation**

## 🛠 **Server-Side Functions**

### 1. **`ENTITY:ApplyEffect(effectName, time, ...)`**

- **Description**: Applies a status effect to the entity (player, NPC, or NextBot).
- **Arguments**:
  - `effectName` *(string)*: The name of the status effect to apply.
  - `time` *(number)*: The duration of the effect in seconds.
  - `...` *(varargs)*: Additional arguments specific to the effect.
- **Usage**:

```lua
-- Example: Applying a "Healing" effect for 10, healing 1 HP each 0.3 seconds.
local player = Entity(1)
player:ApplyEffect("Healing", 10, 1)
```

---

### 2. **`ENTITY:RemoveEffect(effectName)`**

- **Description**: Removes a specific status effect from the entity.
- **Arguments**:
  - `effectName` *(string)*: The name of the status effect to remove.
- **Usage**:

```lua
-- Example: Removing the "Blindness" effect.
local player = Entity(1)
player:RemoveEffect("Blindness")
```

---

### 3. **`ENTITY:ApplyPassive(effectName)`**

- **Description**: Applies a passive ability to the entity.
- **Arguments**:
  - `effectName` *(string)*: The name of the passive ability to apply.
- **Usage**:

```lua
-- Example: Applying a "Fireborn" passive ability.
local npc = Entity(2)
npc:ApplyPassive("Fireborn")
```

---

### 4. **`ENTITY:RemovePassive(effectName)`**

- **Description**: Removes a passive ability from the entity.
- **Arguments**:
  - `effectName` *(string)*: The name of the passive ability to remove.
- **Usage**:

```lua
-- Example: Removing the "Fireborn" passive ability.
local npc = Entity(2)
npc:RemovePassive("Fireborn")
```

---

### 5. **`ENTITY:SoftRemoveEffect(effectName)`**

- **Description**: Gradually removes a status effect by setting its duration to 1 second, simulating a "wearing off" effect.
- **Arguments**:
  - `effectName` *(string)*: The name of the status effect to soft remove.
- **Usage**:

```lua
-- Example: Soft removing the "Poison" effect.
local player = Entity(1)
player:SoftRemoveEffect("Poison")
```

---

### 6. **`ENTITY:HaveEffect(effectName)`**

- **Description**: Checks if the entity currently has a specific status effect.
- **Arguments**:
  - `effectName` *(string)*: The name of the status effect to check.
- **Returns**:
  - *(boolean)*: `true` if the entity has the effect, `false` otherwise.
- **Usage**:

```lua
-- Example: Checking if the player has the "Bleeding" effect.
local player = Entity(1)
local hasEffect = player:HaveEffect("Bleeding")
```

---

### 7. **`ENTITY:HavePassive(effectName)`**

- **Description**: Checks if the entity currently has a specific passive ability.
- **Arguments**:
  - `effectName` *(string)*: The name of the passive ability to check.
- **Returns**:
  - *(boolean)*: `true` if the entity has the passive, `false` otherwise.
- **Usage**:

```lua
-- Example: Checking if the NPC has the "Iron Skin" passive ability.
local npc = Entity(2)
local hasPassive = npc:HavePassive("IronSkin")
```

---

### 8. **`ENTITY:GetTimeLeft(effectName)`**

- **Description**: Gets the remaining time for a specific status effect on the entity.
- **Arguments**:
  - `effectName` *(string)*: The name of the status effect.
- **Returns**:
  - *(number)*: The remaining time in seconds.
- **Usage**:

```lua
-- Example: Checking how much time is left for the "Stunned" effect.
local player = Entity(1)
local timeLeft = player:GetTimeLeft("Stunned")
```

---

### 9. **`ENTITY:ChangeDuration(effectName, time)`**

- **Description**: Changes the duration of an active status effect.
- **Arguments**:
  - `effectName` *(string)*: The name of the status effect.
  - `time` *(number)*: The new duration for the effect.
- **Usage**:

```lua
-- Example: Extending the "Incapacitated" effect duration to 5 more seconds.
local player = Entity(1)
player:ChangeDuration("Incapacitated", 5)
```
---

### 13. **`ENTITY:AddSEFStacks(effect, amount)`**

- **Description**: Adds stacks to a stackable status effect or passive ability.
- **Arguments**:
  - `effect` *(string)*: The name of the effect or passive ability.
  - `amount` *(number, optional)*: The number of stacks to add (default is 1).
- **Usage**:

```lua
-- Example: Adding 3 stacks to the "Temporary Shield" effect.
local player = Entity(1)
player:AddSEFStacks("TempShield", 3)
```

---

### 14. **`ENTITY:SetSEFStacks(effect, amount)`**

- **Description**: Sets the number of stacks for a stackable status effect or passive ability.
- **Arguments**:
  - `effect` *(string)*: The name of the effect or passive ability.
  - `amount` *(number)*: The number of stacks to set.
- **Usage**:

```lua
-- Example: Setting the "Temporary Shield" effect stacks to 25.
local player = Entity(1)
player:SetSEFStacks("TempShield", 25)
```

---

### 15. **`ENTITY:RemoveSEFStacks(effect, amount)`**

- **Description**: Removes a specific number of stacks from a stackable status effect or passive ability.
- **Arguments**:
  - `effect` *(string)*: The name of the effect or passive ability.
  - `amount` *(number, optional)*: The number of stacks to remove (default is 1).
- **Usage**:

```lua
-- Example: Removing 2 stacks from the "Temporary Shield" effect.
local player = Entity(1)
player:RemoveSEFStacks("TempShield", 2)
```

---

### 16. **`ENTITY:ResetSEFStacks(effect)`**

- **Description**: Resets the stack count for a stackable status effect or passive ability to zero.
- **Arguments**:
  - `effect` *(string)*: The name of the effect or passive ability.
- **Usage**:

```lua
-- Example: Resetting the stacks for the "Temporary Shield" effect.
local player = Entity(1)
player:ResetSEFStacks("TempShield")
```

---

### 17. **`ENTITY:ClearSEFStacks()`**

- **Description**: Clears all stacks of status effects and passive abilities from the entity.
- **Usage**:

```lua
-- Example: Clearing all effect stacks from a player.
local player = Entity(1)
player:ClearSEFStacks()
```

---

### 18. **`ENTITY:GetSEFStacks(effect)`**

- **Description**: Retrieves the current number of stacks for a specific status effect or passive ability.
- **Arguments**:
  - `effect` *(string)*: The name of the effect or passive ability.
- **Returns**:
  - *(number)*: The number of stacks.
- **Usage**:

```lua
-- Example

: Checking the number of "Temporary Shield" stacks.
local player = Entity(1)
local stacks = player:GetSEFStacks("TempShield")
```
---

### 💡 BaseStat System 

---

### 10. **`BaseStatAdd(ent, stat, value)`**

- **Description**: Increases a base stat for the entity.
- **Arguments**:
  - `ent` *(Entity)*: The entity whose stats will be modified.
  - `stat` *(string)*: The name of the stat (e.g., `MaxHealth`, `RunSpeed`).
  - `value` *(number)*: The value to add to the stat.
- **Usage**:

```lua
-- Example: Increasing a player's max health by 20 points.
BaseStatAdd(player, "MaxHealth", 20)
```

---

### 11. **`BaseStatRemove(ent, stat, value)`**

- **Description**: Decreases a base stat for the entity.
- **Arguments**:
  - `ent` *(Entity)*: The entity whose stats will be modified.
  - `stat` *(string)*: The name of the stat.
  - `value` *(number)*: The value to remove from the stat.
- **Usage**:

```lua
-- Example: Decreasing a player's run speed by 50 units.
BaseStatRemove(player, "RunSpeed", 50)
```

---

### 12. **`BaseStatReset(ent, stat)`**

- **Description**: Resets a base stat to its default value.
- **Arguments**:
  - `ent` *(Entity)*: The entity whose stat will be reset.
  - `stat` *(string)*: The name of the stat.
- **Usage**:

```lua
-- Example: Resetting a player's walk speed to its default value.
BaseStatReset(player, "WalkSpeed")
```

---
## 🌐 **Client-Side Functions**

### 1. **`PLAYERCLIENT:HaveEffect(effectName)`**

- **Description**: Checks if the local player currently has a specific status effect.
- **Arguments**:
  - `effectName` *(string)*: The name of the status effect to check.
- **Returns**:
  - *(boolean)*: `true` if the player has the effect, `false` otherwise.
- **Usage**:

```lua
-- Example: Checking if the local player has the "Burning" effect.
local hasEffect = LocalPlayer():HaveEffect("Burning")
```

---

### 2. **`PLAYERCLIENT:HavePassive(effectName)`**

- **Description**: Checks if the local player currently has a specific passive ability.
- **Arguments**:
  - `effectName` *(string)*: The name of the passive ability to check.
- **Returns**:
  - *(boolean)*: `true` if the player has the passive ability, `false` otherwise.
- **Usage**:

```lua
-- Example: Checking if the local player has the "Iron Skin" passive ability.
local hasPassive = LocalPlayer():HavePassive("IronSkin")
```

---

### 3. **`PLAYERCLIENT:GetTimeLeft(effectName)`**

- **Description**: Gets the remaining time for a specific status effect applied to the local player.
- **Arguments**:
  - `effectName` *(string)*: The name of the status effect.
- **Returns**:
  - *(number)*: The remaining time in seconds. Returns `0` if the effect is not active.
- **Usage**:

```lua
-- Example: Checking how much time is left for the "Healing" effect on the local player.
local timeLeft = LocalPlayer():GetTimeLeft("Healing")
```

---

### 4. **`PLAYERCLIENT:GetSEFStacks(effectName)`**

- **Description**: Retrieves the current number of stacks for a specific status effect or passive ability on the local player.
- **Arguments**:
  - `effectName` *(string)*: The name of the effect or passive ability.
- **Returns**:
  - *(number)*: The number of stacks. Returns `0` if the effect or passive is not active.
- **Usage**:

```lua
-- Example: Checking the number of "Temporary Shield" stacks on the local player.
local stacks = LocalPlayer():GetSEFStacks("TempShield")
```

---

