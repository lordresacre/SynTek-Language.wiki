# ⚡ Operators

Syn'Tek has exactly **4 operators**. They are the connective tissue of every sentence.

## Overview

| Operator | Name | Pronunciation | Function | Human Equivalent |
| :---: | :--- | :--- | :--- | :--- |
| `::` | Definition | *Zed* | Links command to object | "is", "defines", "targets" |
| `>>` | Output | *Ash* | Direction/result | "to", "towards", "for", "gives" |
| `//` | Parameters | *Vel* | Adds details/modifiers | "with", "using", "details" |
| `!` | Execute | *Kree* | Urgency/immediate action | "Now!", "Do it!", "Urgent!" |

---

## `::` — Definition (Zed)

### Purpose
Links a **subject** to its **predicate** — an action to its object, or an entity to its state.

### Usage Patterns

**Command to Object:**

ETCH :: RATION
→ Get food

SPAWN :: CONTENT
→ Create content

BREACH :: NODE
→ Hack the system

**Entity to State:**

SELF :: OPTIMAL
→ I'm fine

VEHICLE :: DAMAGED
→ Car is broken

SECTOR :: HOT
→ Area is dangerous

**Entity to Entity:**

SELF :: PAIR
→ I am their partner

TARGET :: RIVAL
→ They are an enemy

### Rules
- Every sentence MUST have at least one `::`
- `::` always separates the WHAT from the WHO/WHICH
- Can appear multiple times in complex sentences

---

## `>>` — Output (Ash)

### Purpose
Indicates **direction**, **destination**, **recipient**, or **result**.

### Usage Patterns

**Direction/Destination:**

TRAVERSE :: SELF >> SECTOR [WORK]
→ I'm going TO work

FETCH :: RATION >> HQ
→ Buy food, bring TO home

**Recipient:**

TRANSFER :: CREDITS >> TARGET
→ Send money TO them

WHISPER :: CONTENT >> TARGET [PAIR]
→ Send message TO my partner

**Result/Outcome:**

DOSE :: DISTILL // OVERCLOCKED >> CORTEX :: CORRUPT
→ Drank too much, RESULTING IN mental breakdown

GRIND :: SELF // SHIFT [DECA] >> BURNOUT
→ Working 10h, RESULTING IN burnout

### Rules
- `>>` always points FROM the action TOWARDS the outcome
- Think of it as an arrow: `ACTION → DESTINATION`
- Can appear multiple times: `A >> B >> C` (chain of results)

---

## `//` — Parameters (Vel)

### Purpose
Adds **details**, **modifiers**, **conditions**, or **specifications** to any part of the sentence.

### Usage Patterns

**Adding details to objects:**

FETCH :: RATION // PIZZA
→ Get food, SPECIFICALLY pizza

VEHICLE // FAST
→ A car, THAT IS fast

**Adding method/means:**

TRAVERSE :: SELF >> BASE // VEHICLE
→ Go to work BY CAR

BREACH :: NODE // ZERO-DAY
→ Hack the system USING a zero-day exploit

**Adding conditions:**

MESH :: PAIR // WARM
→ Have sex WITH love (making love)

STRIKE :: TANGO // EDGE
→ Attack the enemy WITH a knife

### Alternative: Square Brackets `[]`
In written form, `//` can be replaced with `[]` for cleaner inline specs:

FETCH :: RATION // PIZZA = FETCH :: RATION [PIZZA]
VEHICLE // SPEED: FAST = VEHICLE [SPEED: FAST]
UNIT // FEMALE // YOUNG = UNIT [F, YOUNG]

### Rules
- `//` is always OPTIONAL (sentences work without it)
- Multiple `//` can stack: `COMMAND :: OBJECT // DETAIL1 // DETAIL2`
- `//` modifies the token BEFORE it

---

## `!` — Execute (Kree)

### Purpose
Makes the sentence **urgent**, **imperative**, or **immediately executable**.

### Usage Patterns

**Urgency:**

FETCH :: RATION >> HQ !
→ Get food to the house NOW!

HEAL :: UNIT >> SECTOR [HOSPITAL] !
→ Get this person to the hospital IMMEDIATELY!

**Commands (military/forceful):**

TRAVERSE :: SQUAD >> BUNKER !
→ Team, MOVE to the bunker!

BREACH :: NODE [TARGET] !
→ HACK the system NOW!

**Emergency:**

VALVE :: CRITICAL // FLATLINE :: PENDING >> HEAL :: NOW !
→ Heart attack, about to die, EMERGENCY TREATMENT!

### Rules
- `!` ALWAYS goes at the END of the sentence
- Can be doubled `!!` for extreme urgency
- Pronounced as "KREE" — a sharp, commanding sound
- Never used in questions (use `?` instead)

---

## Operator Precedence

When reading a Syn'Tek sentence, process operators in this order:

1. `::` — Understand WHAT is linked to WHAT
2. `//` or `[]` — Add the DETAILS
3. `>>` — Determine the DIRECTION/RESULT
4. `!` or `?` — Apply URGENCY or QUERY mode

### Full Example Breakdown:

FETCH :: RATION [PIZZA] // VEHICLE >> HQ !

| Step | Operator | Reading |
| :--- | :--- | :--- |
| 1 | `::` | FETCH targets RATION → "Get food" |
| 2 | `[]` | RATION is specified as PIZZA → "Get pizza" |
| 3 | `//` | Method is VEHICLE → "Get pizza by car" |
| 4 | `>>` | Destination is HQ → "Get pizza by car to home" |
| 5 | `!` | Urgency → "Get pizza by car to home NOW!" |


