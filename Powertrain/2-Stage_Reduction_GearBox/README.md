# 2-Stage Reduction Gearbox

## What it does

This gearbox sits between the CVT and the wheels. It **reduces the speed by 7 times and multiplies the torque by 7 times** (overall ratio 7.0 : 1). The engine and CVT spin too fast and give too little torque to drive the wheels directly, so the gearbox brings the speed down to what the wheels need and raises the torque to push the 260 kg vehicle up hills and through mud.

The CVT ratio keeps changing between 3.10 : 1 (low ratio, for torque) and 0.91 : 1 (high ratio, for speed), and the gearbox multiplies whatever comes out of it by 7:

| Condition | Engine | CVT ratio | Gearbox input | Gearbox output (to wheels) | Vehicle speed |
|---|---|---|---|---|---|
| **High torque**: launch, steep climb, mud | 2500 rpm, 27.7 Nm | 3.10 : 1 | 806 rpm, 85.9 Nm | **115 rpm, 601 Nm** | 12.3 km/h |
| **High speed**: top speed on a straight | 3800 rpm, 22.4 Nm | 0.91 : 1 | 4176 rpm, 22.4 Nm | **597 rpm, 157 Nm** | 63.7 km/h |

*(Torques are before gear losses, as used for design. 3800 rpm is the highest governor setting the BAJA SAEINDIA 2026 rulebook allows.)*

### Separate drive to the rear and the front

The vehicle is full-time 4WD, so the gearbox drives the rear and the front wheels through **two separate paths**. Both paths end at the same total reduction of **6.95 : 1** (nominally 7.0). This is needed because the front and rear wheels must turn at the same speed, or the tyres would fight each other.

**Rear path (all reduction inside the gearbox):**

Input shaft → **Stage 1: 19/49 teeth = 2.58 : 1** → intermediate shaft → **Stage 2: 23/62 teeth = 2.70 : 1** → rear axle

Rear total = 2.58 × 2.70 = **6.95 : 1**. The gearbox output shaft *is* the solid rear axle.

**Front path (reduction split between the gearbox and the front axle):**

Input shaft → **Stage 1: 2.58 : 1** → intermediate shaft → **transfer bevels 26/26 = 1 : 1** (turns the drive towards the front) → prop shaft → **front crown pair 23/62 = 2.70 : 1** (at the front axle) → front wheels

Front total = 2.58 × 1 × 2.70 = **6.95 : 1**

So the rear gets both reductions inside the gearbox, while the front takes only the first reduction from the gearbox and gets the second one at the front axle. Keeping the final 2.70 reduction at the front axle means the prop shaft carries less torque, so it can be lighter.

**Status:** designed and analysed, not yet built or tested.

```mermaid
flowchart LR
    E["<b>Engine</b><br/>Honda GX430<br/>27.7 Nm @ 2500 rpm"] --> C["<b>CVT</b><br/>3.10 → 0.91 : 1"]
    C --> G["<b>2-Stage Gearbox</b><br/>Stage 1: 2.58 : 1"]

    subgraph rear["Rear path"]
        RCV["<b>CV axles</b>"] --> RW["<b>Rear wheels</b>"]
    end

    subgraph front["Front path"]
        P["<b>Propeller shaft</b>"] --> D["<b>Front differential</b><br/>crown pair 2.70 : 1"]
        D --> FCV["<b>CV axles</b>"] --> FW["<b>Front wheels</b>"]
    end

    G -->|"Stage 2: 2.70 : 1"| RCV
    G -->|"Transfer bevels 1 : 1"| P
```

