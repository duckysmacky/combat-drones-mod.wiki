# Gameplay

Combat Drones has three vehicle families: hand-flown multirotors, fixed-wing units launched from ramps and
runways, and a vertically launched cruise missile. Keybinds for all of them are on the [Controls](Controls) page.

## FPV drones

Racer Drone, Standard Drone, Recon Drone.

1. Place a drone and right-click it with an **FPV Remote** to link it to you.
2. Right-click it with a **Battery Pack**. Light packs are fast but run out quickly; heavy packs last long but are
   slower. The Standard Drone can also take a **Fragmentation Grenade**.
3. Wear the **FPV Goggles**, hold the remote and press **G** to fly.

While you fly, your body stays where you were standing and can still be hit, and other players can hear its radio
static. FPV drones explode on any impact. Past half of its range the camera feed fills with more and more static.

However you leave a drone (exit, fly out of range, take off the goggles), it keeps going on your last input.
Taking it back picks up in the same flight mode.

## DJI Drone

A stable camera quadcopter that drops bombs from above. Link and power it like an FPV drone, but load it with
**drop bombs** instead of a grenade.

## Ramp and runway launched units

Loitering munitions, Striker, Spitfire, Gunship, Stealth Bomber, Recon UAV.

1. Place a **Munition Ramp** (loitering munitions), a **Light Runway** (Striker, Spitfire, Recon UAV) or a
   **Heavy Runway** (Gunship, Stealth Bomber, and light planes too), then right-click it with the unit. Runways are
   big flat strips (2 x 6 and 3 x 10 blocks) and need solid, clear ground.
2. Fuel the unit with its fuel (**100LL Avgas Fuel** for munitions, **Jet A-1 Fuel** for light planes, **JP-8
   Military Grade Fuel** for heavy planes) and load ammo by right-clicking the ramp or runway with them.
3. Ramps and runways link to your **Mission Planner** when you place them. From then on you can plan and launch
   from anywhere. Right-click one with the planner to open it with the unit selected.
4. Open the planner (right-click air), plan a route on the map and press **Launch**. Some units also offer
   **Launch & Fly**.

Planes spool up for a few seconds, roll down the runway and climb out before turning onto their route.

### End of route

You choose what a unit does when it reaches the end of its route:

- Loitering munitions: **Loiter**, **Dive** on the last waypoint, or **Destroy** a target marked on the map or in
  the world.
- Planes: **Loiter** or **Land on runway** (right-click a runway on the map and pick **Land here**, or use
  **Return to runway** in flight). The autopilot flies the approach, rolls out and parks the plane, ready to
  refuel, rearm and launch again.
- Recon UAV: **Loiter**, **Loop** or **Land on runway**.

### Bombing runs

The **Stealth Bomber** can bomb on its route without you: right-click the planner map for **Add drop point here**,
or right-click a waypoint and set **Drop** to *Single* (one bomb) or *Carpet* (a strip of bombs of the length you
choose). The map shows where the bombs should land.

### In flight

In the planner, the number keys select units from the list. **Shift+right-click** with the planner takes control
of your last selected unit if it is flying.

Once a unit is in the air, you can **View** through its camera or **Take control**. Planes have no warhead, but
their fuel and ammo still explode if they crash. They only survive a proper landing on a runway. A plane shot down
doesn't explode on the spot: it falls in a burning spiral with its pilot aboard and explodes on impact.

## Cruise Missile

1. Place a **Missile Launch Pad**, load a **Cruise Missile** and fuel it with **JP-10 Missile Fuel**.
2. Link a **Missile Control Tablet** to the pad, open the tablet and press **LAUNCH**.
3. The missile climbs out of sight and waits on standby until its fuel runs out.
4. Press **SELECT TARGET** and click a point on the map. You take over high above that point and steer the dive.
   Hold LMB to boost.

Everyone near the target hears a siren and gets an inbound warning. The missile is very tough, but it can be shot
down on the pad, during the climb and in the dive.

## Recon and target locking

The Recon Drone and the Recon UAV spot enemies for you and your team and mark them on your map. A locked target
stays tracked even once it is out of sight.

## Counter-drone gear

Every vehicle can be shot down and can be heard from far away. Remote pilots leave their body behind, and it gives
off radio static.

| Item | What it does |
|---|---|
| Pilot Detector | Right-click to scan nearby. Enemy pilots flying remotely get a red dot over their body for a while, even through walls. Recharges between uses |
| EMP Field Station | A placed device. Right-click it to switch on an EMP field (24 blocks) around it. It drains its charge while on and recharges while off. Sneak + right-click picks it up |
| EMP Blast Gadget | Hand-held. Right-click, and after a short build-up an EMP field grows around you (18 blocks). Recharges slowly |
| EMP Gun + EMP Cell | Shoulder-fired. Hold left-click to charge, release to fire an orb that flies straight, so lead your target. Its EMP field (12 blocks) travels with the orb or bursts where it lands. Right-click to aim |
| Stinger + Stinger Missile | Shoulder-fired anti-air launcher. Hold right-click to scope, keep an aircraft in the circle until it locks, then left-click to fire a homing missile |

### How EMP fields behave

An EMP field acts on every vehicle that is flying inside it, and spares your own (or your team's, depending on the
config). By default it disables them: the vehicle loses control and its motors cut out. It glides down, and flies
on when the EMP wears off, but hitting anything on the way down destroys it. A pilot keeps their view, so they can
be ready to catch it.

Ramps and runways inside the field are knocked out for a while: nothing launches or lands. A field can also be set
to destroy vehicles outright. Units sitting on a ramp or runway, and missiles on their pad, are untouched.

### The Stinger

The Stinger only locks flying aircraft, never players or mobs. It downs anything up to the Striker in one hit,
while bigger planes and the cruise missile take two or three. Reload both launchers with **R** while holding them.
