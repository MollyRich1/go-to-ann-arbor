# M-Den Michigan Outerwear

**Status:** Design ready for implementation; candidate hotspot checked in game  
**Scope:** Hackathon feature proposal; no implementation started

## Summary

Let the player pick up and wear a maize-and-blue striped sweatshirt-style top by visiting one M-Den location in Ann Arbor. The first version adds a procedural stripe style to the player's existing clothing shape rather than adding a new garment model or a clothing screen.

## Player experience

1. The player walks to the M-Den Team Shop at Crisler Center.
2. Within 3 m of the shop-side interaction point and on foot, the game shows an interaction hint: **“F: Get Michigan gear”** (or the equivalent controller prompt).
3. The player presses the existing interact button.
4. The player's top changes to the maize-and-blue striped style and stays that way after leaving the shop.
5. The item has two states: **not equipped** and **equipped**. The interaction changes not equipped to equipped once. It is not a toggle; reaching the spot again does not remove the outfit.

The item is free, immediately equipped, and remains equipped after a page reload. There is no purchase flow, inventory, or equipment menu. After equipping it, the prompt disappears.

## Location

Use the M-Den Team Shop listed at Crisler Center, 333 E Stadium Blvd. The game already has a Crisler Center landmark and teleport destination, so this location fits the existing map.

**Hotspot world position:** `(145, 1688)`, approximately 3 m south of the mapped south edge of Crisler Center, beside a visible south-side doorway. Use a 3 m interaction radius. The existing Crisler teleport arrives at `(165, 1708)` in the parking area, so it is useful for reaching the area but too far away to serve as the hotspot.

The exterior is rendered generically in game: it does not identify a particular M-Den door. The interaction hint names the M-Den and Michigan gear, making the gameplay location clear without adding a store sign or interior.

The official store listing is at <https://mdenshop.com/pages/michigan-retail-locations>.

## Appearance

Use the player's existing clothing shape and add a procedural **striped sweatshirt style**:

- Four broad, horizontal bands alternate maize and Michigan blue.
- Bands wrap around the torso and continue across both sleeves.
- Use solid Michigan blue at the neckline and sleeve cuffs where needed to keep the edges clean.
- Suppress the existing outerwear's zipper detail for this style so it reads as a sweatshirt.
- Do not add a block-M logo, a new hood, a texture, or new garment geometry.

Unlike the existing `MAIZE_BLUE` style, which chooses one outerwear color from the player's appearance seed, this style must show both colors in a stable, intentional pattern.

## Scope boundaries

Included:

- One M-Den interaction point at Crisler Center, at `(145, 1688)` in the game's world coordinates.
- A proximity prompt within 3 m and activation using the existing interact input (F / mapped controller button).
- Applying the new procedural maize-and-blue stripe style to the player's existing clothing shape.
- Keeping the style equipped after leaving the location and after reload.

Not included:

- Additional M-Den locations.
- Entering or modelling the store interior.
- Money, prices, purchase confirmation, or inventory.
- A hat, logo, new garment mesh, texture, or clothing selection UI.
- A way to remove or switch the outfit in the MVP.
- Changes to pedestrians or other players' appearance.

## Implementation notes

- Player appearance is built from `PersonRig` in `Web/js/controllers.js` and rendered through the character crowd path.
- `Web/js/pedestrians.js` exports `PERSON_STYLE`; `PersonRig.setStyle()` writes style flags used by the procedural clothing material. Add a distinct striped style flag and set it only on the player so pedestrians keep their current clothing. The material already separates torso and sleeve shading and exposes local garment coordinates that can drive the stripe pattern.
- Nearby interactions and the F-key action are coordinated in `Web/js/main.js` alongside golf, fishing, transit, and vehicle interactions. The gear hotspot is available only while the player is on foot.
- Persist the equipped state with the existing `save()` / `load()` helpers under `mdenOuterwear: true`. A missing key means not equipped, so existing saves remain valid without migration.
- Check the M-Den hotspot before normal vehicle entry in the F-interaction priority, but only while the player is on foot and within 3 m. Outside that radius, existing F interactions keep their current behavior.
- Apply the style to the on-foot player rig only. Vehicle rider representations and other players remain unchanged in the MVP.

## Acceptance criteria

- The player sees no gear prompt when away from the M-Den interaction point.
- The prompt appears within 3 m of the hotspot when the player is on foot.
- F and the mapped controller interaction both equip the style.
- The player's top visibly shows alternating horizontal maize-and-blue stripes around the torso and across the sleeves; pedestrians remain unchanged.
- The appearance remains equipped after the player walks away and after reloading the game.
- The gear interaction does not prevent normal nearby interactions from working elsewhere.

## Verification notes

- The running preview was opened at Crisler Center and walked from the teleport arrival toward its south frontage. The arrival is in the parking area; the south-side doorway is a more appropriate hotspot area. The chosen `(145, 1688)` point is based on the mapped footprint and this visual approach; tune it by a few metres if collision or sidewalk placement requires it.
- The M-Den itself is not visually distinguished from the generic Crisler exterior. The prompt is the identifying cue in the MVP.
- After implementation, check stripe continuity across the torso and sleeves, the solid neckline/cuffs, and that the rest of the character remains unchanged.

## Risks / constraints

- The striped sweatshirt is a procedural appearance over the existing clothing shape, not a new sweatshirt asset. It will not have a hood or Michigan logo.
- The player can be rendered through a separate rider rig on some vehicles. The MVP is explicitly on-foot; matching the outfit on vehicle riders can be added later if needed.
