# 🛠️ Core Syntax

## The Fundamental Pattern

All Syn'Tek communication follows the **Transaction Pattern**:

[COMMAND] :: [OBJECT] >> [RESULT / DESTINATION]

This mirrors how APIs work:

POST /fetch { object: "ration" } → response: { destination: "HQ" }

## Sentence Types

### 1. Action Sentence (Most Common)
Tells someone/something to DO something.

COMMAND :: OBJECT >> DESTINATION

**Examples:**

FETCH :: RATION >> HQ
→ Buy food, bring it home

TRAVERSE :: SELF >> SECTOR [WORK]
→ Go to work

TRANSFER :: CREDITS >> TARGET
→ Send money to them

### 2. Status Sentence
Describes a STATE or CONDITION.

ENTITY :: STATE

**Examples:**

SELF :: OPTIMAL
→ I'm fine

VEHICLE :: DAMAGED
→ The car is broken

CORTEX :: OVERCLOCKED
→ Mentally exhausted

### 3. Query Sentence
Asks a QUESTION. Add `?` at the end.

STATUS :: ENTITY ?

**Examples:**

STATUS :: TARGET ?
→ How are you?

SECTOR :: CLEAR ?
→ Is the area safe?

CREDITS :: SELF ?
→ How much money do I have?

### 4. Complex Sentence
Combines multiple actions or conditions.

COMMAND :: OBJECT // PARAMETERS >> RESULT + COMMAND :: OBJECT

**Examples:**

FETCH :: RATION [PIZZA] // VEHICLE >> HQ + SPAWN :: HYDRA [BREW]
→ Buy pizza by car, bring it home, and make coffee

TRAVERSE :: PACK >> SECTOR [BAR] // HYDRA [DISTILL] + CHEM [HAZE]
→ Go to the bar with the crew for drinks and joints

### 5. Conditional Sentence
Uses status checks before commands.

IF ENTITY :: STATE >> COMMAND :: OBJECT

**Examples:**

IF CREDITS :: NULL >> ABORT :: FETCH
→ If I have no money, don't buy anything

IF ATMO :: STORM >> FORTIFY :: HQ
→ If there's a storm, barricade the house

IF TANGO :: HOSTILE >> EQUIP :: IRON
→ If the enemy is hostile, arm up

## Nesting

Commands can be nested using `[]`:

FETCH :: PROTOCOL [SPAWN :: NOVA // FIELD] >> SELF
→ Get me the instructions [for making an explosive, improvised]

The inner brackets contain a sub-command that describes what the outer command targets.

## Chaining

Multiple actions can be chained with `+` or on new lines:

SCAN :: SECTOR + EQUIP :: IRON + TRAVERSE :: BUNKER
→ Scan the area, arm up, and move to the bunker

Or vertically for complex operations:

SCAN :: NODE [TARGET] // MESH
BREACH :: FIREWALL // ZERO-DAY
INJECT :: PAYLOAD [ROOTKIT]
EXFIL :: DUMP >> PROXY [DARKNET]
WIPE :: LOG >> CLOAK

## Addressing

### Self-reference

SELF :: [STATE] → I am [state]
COMMAND :: SELF → Do [action] to me

### Targeting others

TARGET :: [STATE] → They are [state]
COMMAND :: TARGET → Do [action] to them
TARGET [UNIT F] → A specific female person
TARGET [PAIR] → My partner
TARGET [PACK] → My friends/group

### Speaking TO someone

COMMAND :: OBJECT >> TARGET
→ [Do action] [to object] [for/to them]

## Priority / Urgency Levels

| Level | Syntax | Meaning |
| :--- | :--- | :--- |
| Normal | `FETCH :: RATION >> HQ` | Standard request |
| Urgent | `FETCH :: RATION >> HQ !` | Do it now |
| Critical | `FETCH :: RATION >> HQ !! CRITICAL` | Emergency |
| Query | `FETCH :: RATION >> HQ ?` | Is this possible? |



