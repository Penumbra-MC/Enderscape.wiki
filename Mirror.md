<table>
  <tr>
    <td align="center" style="padding-bottom: 8px;">
      <strong>Mirror</strong><br><br>
      <img src="https://i.imgur.com/TzePZMi.png" width="128" />
    </td>
  </tr>
  <tr>
    <td>
      <table>
        <tr>
          <td><strong><a href="https://minecraft.wiki/w/Rarity" target="_blank" rel="noopener noreferrer">Rarity tier</a></strong></td>
          <td>Rare</td>
        </tr>
        <tr>
          <td><strong><a href="https://minecraft.wiki/w/Renewable_resource" target="_blank" rel="noopener noreferrer">Renewable</a></strong></td>
          <td>No</td>
        </tr>
        <tr>
          <td><strong>Stackable</strong></td>
          <td>No</td>
        </tr>
        <tr>
          <td><strong>Fuel Capacity</strong></td>
          <td>5</td>
        </tr>
      </table>
    </td>
  </tr>
</table>

#

Mirrors are tools used for teleporting to [Lodestones](https://minecraft.wiki/w/Lodestone). They use [Nebulite](https://github.com/they-made-enderscape/enderscape/wiki/Nebulite) for fuel, and are obtained from Stronghold library chests and vaults in [End Cities](https://github.com/they-made-enderscape/enderscape/wiki/End-City).

## Obtaining

### Generated Loot

| Item   | Structure  | Container | Quantity | Chance |
|--------|------------|-----------|----------|--------|
| Mirror | Stronghold | Chest     | 1        | 18.0%  |
| Mirror | End City   | End Vault | 1        | 10.0%   |

## Usage

Mirrors require **Nebulite** as fuel. Left-clicking a Mirror with a Nebulite gem in your inventory will consume the gem and add one unit of fuel, up to the maximum of five.

### Cost

Each teleport costs 1 unit of energy, plus one unit for every distance increment traveled from the linked Lodestone. The base increment is 500 blocks, increasing by 250 blocks per Resonance level, up to a maximum of 1250 blocks per unit with Resonance III.

Traveling between dimensions with Transdimensional always consumes the Mirror's maximum fuel capacity.

### Teleporting

To teleport, a Mirror must meet the following requirements:
- It must be linked to a Lodestone (use the Mirror on one to link).
- It must be in the same dimension as the Lodestone, or have the Transdimensional enchantment.
- The coordinate scales of both dimensions must match (Overworld to Nether is not allowed).
- The destination must be within range, based on the Mirror's fuel capacity.
- The Mirror must have enough fuel to cover the teleportation cost.
- The user must not exceed size limits.
- The target location must have enough room for the user.

If all checks pass, the user is teleported to the Lodestone’s dimension and a nearby safe location. They will also dismount any ridden mobs or vehicles, stop gliding with Elytra, and have their fall distance reset. A five second cooldown applies if the user is a Player.

### Dispensers

Dispensers can use Mirrors, teleporting any valid entity in front of their face. This consumes fuel and applies the same cooldown to Players.

Entities that are too large cannot be teleported, and certain mobs (such as Wardens, Withers, and Elder Guardians) cannot be teleported.

### Interface

The fuel amount is shown on the fuel bar beneath the item icon in the inventory and hotbar, as well as within the item tooltip and first-person HUD when held.

#### First-person HUD

When held, a fuel bar will appear above the crosshair. The full length represents maximum fuel capacity, pink units show the current fuel amount, and glowing white units indicate the teleportation cost. 

When enchanted with Transdimensional, in a different dimension, and at maximum fuel, the bar will glow, indicating that you can teleport between dimensions. 

If there's an issue, such as insufficient fuel or being in a different dimension without Transdimensional, a glowing red outline will appear around the fuel bar.

<table>
  <tr>
    <th>Normal</th>
    <th>Transdimensional</th>
    <th>Error</th>
  </tr>
  <tr>
    <td><img src="https://i.imgur.com/odQSN7s.png" alt="Nebulite Tool HUD" width="200"></td>
    <td><img src="https://i.imgur.com/1ObSg9l.png" alt="Transdimensional HUD" width="200"></td>
    <td><img src="https://i.imgur.com/QCaN5Vr.png" alt="Error HUD" width="200"></td>
  </tr>
</table>


### Enchantments

The Mirror can receive the following enchantments:

| Name            | Description                                                               | Max Level |
|-----------------|---------------------------------------------------------------------------|-----------|
| Resonance       | Enhances the fuel efficiency of Nebulite tools.                           | III       |
| Transdimensional| Allows teleportation between dimensions with matching coordinate scales.  | I         |


## Advancements

| Icon   | Name                       | Actual Requirements                                                               |
|--------|----------------------------|-----------------------------------------------------------------------------------|
<img src="https://i.imgur.com/TzePZMi.png" width="32"/> | Through the Looking Glass  | Teleport with a Mirror. |
<img src="https://i.imgur.com/TzePZMi.png" width="32"/> | Not Quite Long Distance    | Use a Mirror to teleport a horizontal distance of 2000 blocks or more. |
<img src="https://i.imgur.com/TzePZMi.png" width="32"/> | A Link Between Worlds      | Teleport to a different dimension using a Mirror. |

## Trivia
- The Mirror was originally inspired by the Magic Mirror from _The Legend of Zelda: A Link to the Past_, an item that lets the player instantly travel between the Light World and Dark World.
- The Mirror item texture was meant to occasionally blink, but this wasn't implemented due to issues with Minecraft's animation system.
