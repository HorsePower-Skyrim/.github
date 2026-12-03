# HorsePower: Modernized Horse Riding for Skyrim Special Edition with Mounted Combat and Dynamic Horse Movement

HorsePower overhauls mounted gameplay in Skyrim Special Edition with directional horse animations, responsive turning and jumping, and a broader set of riding and combat actions. It also adds horse feeding, sprint swimming, terrain reactions, and physical responses that give mounted travel and encounters more distinct behavior.

> **[Download the latest version of HorsePower →](https://www.nexusmods.com/skyrimspecialedition/mods/169335)**

![A rider mounted on a black horse along a forest road in Skyrim](https://staticdelivery.nexusmods.com/mods/1704/images/169335/169335-1768427081-913889697.png)

## Directional Riding, Turning, and Jumping

HorsePower adds directional animations for walking, trotting, running, sprinting, swimming, jumping, falling, and landing. Movement blends respond to the horse's direction and speed. When an effect slows a sprint, such as an ice spell or a water-related movement effect, the animation transitions toward a run instead of continuing to show a full-speed sprint.

Sharp turns can use dedicated 90- and 180-degree in-place animations that follow rider input and can be interrupted. They also work while moving or when the horse is blocked by an object, allowing it to change direction without a wide turning arc.

Jumping receives changes to both timing and follow-through. A second jump input while the horse is rearing triggers a higher vertical leap, while revised fall and landing behavior prevents the jump animation from ending before the horse reaches the ground. Stopping a sprint triggers a braking animation; sprinting into an obstacle can also make the horse rear up. This sprint-interruption behavior can be toggled in the INI settings.

The configuration menu also includes controls for matching animation blend values to movement speeds set by ESP records.

## Mounted Combat and Horse-Directed Attacks

Mounted weapon attacks support quick follow-ups from either side. A second attack input can continue a left-to-right or right-to-left sequence, and follow-ups can branch from power attacks. Attacks can be chained repeatedly while moving, giving mounted combat a more continuous rhythm.

HorsePower also adds attacks performed by the mount. A tap of the shout command sends the horse into a forward attack, while holding it triggers a backward kick that can ragdoll targets. The forward attack's damage scales with the player's unarmed damage. Attack animation and success depend on the ground angle, and attacks against neutral NPCs count as player-initiated hits.

A sprint jump can knock down NPCs as the horse passes over them. When grazing is enabled, this attack is unavailable while the horse is hungry. Horses also react to repeated hits in combat by occasionally rearing up.

## Grazing, Feeding, and Horse Condition

The grazing system restores the horse's feeding behavior and links it to a changing hunger state. Horses can graze on their own, or the rider can prompt feeding while mounted. On grassy ground, the grazing animation can also be used instead of the usual petting interaction.

Horse condition moves through six stages, from Full to Hungry. Grazing raises the condition, while time without feeding lowers it. A Well Fed horse gains additional stamina, and a Vigorous horse gains additional health. At the Hungry stage, stamina is reduced and sprint-jump knockdowns are disabled while grazing is active. Notifications shown while riding communicate the current condition.

## Terrain, Swimming, and Physical Reactions

Horses can slide down steep slopes, and sufficiently severe inclines can knock them down. Swimming has its own movement behavior: sprint input can be used in water, and the horse carries its sprint state from ground movement into swimming. A slower floating idle and adjusted swimming animations distinguish resting in water from active movement.

The overhaul removes the horse's previous ragdoll immunity, allowing spells and shouts to knock it off balance and throw the rider back with it. Horse fall damage is reduced, while jump and landing sounds respond to the surface material. Outside combat, the rider can pet an idle horse without switching to the vanity camera; the horse looks toward the player when dismounted and shakes its head when mounted.
