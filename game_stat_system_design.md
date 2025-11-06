# Game Stat System Design Document
## Roguelike RPG inspired by Octopath Traveler

---

## Overview

This document outlines the complete stat system for a roguelike RPG with 4-party battles, inspired by Octopath Traveler but designed for run-based progression without leveling or SP systems. The design prioritizes:

- **Narrow power scaling** (~30% growth over a full run)
- **Predictable balance** (easy to tune enemy encounters)
- **Meaningful equipment choices** without overwhelming power creep
- **Comfortable hit rates** that avoid frustration
- **Rewarding critical hits** without dominating gameplay

---

## Core Stats

### Base Character Stats (Starting)

| Stat | Range | Notes |
|------|-------|-------|
| **HP** | 250-300 | Tanks: 300, Glass cannons: 250 |
| **Attack** | 72-80 | Physical DPS: 80, Mages/Supports: 72 |
| **Defense** | 64-72 | Tanks: 72, Fragile characters: 64 |
| **Magic Attack** | 72-80 | Mages: 80, Physical characters: 72 |
| **Magic Defense** | 64-72 | Magic tanks: 72, Others: 64 |
| **Speed** | 64-88 | Fast characters: 88, Slow tanks: 64 |
| **Accuracy** | 80-96 | Inaccurate: 80, Precise strikers: 96 |
| **Evasion** | 72-88 | Tanks: 72, Dodgy characters: 88 |
| **Critical** | 64-88 | Low crit: 64-72, High crit: 84-88 |

### Enemy Stats by Progression

#### Early Enemies (Acts 1-2)
- **HP**: 180-250
- **Attack**: 60-72
- **Defense**: 56-64
- **Magic Attack**: 60-72
- **Magic Defense**: 56-64
- **Speed**: 56-72
- **Accuracy**: 76-84
- **Evasion**: 68-76
- **Critical**: 56-64

#### Mid Enemies (Act 3)
- **HP**: 280-350
- **Attack**: 80-88
- **Defense**: 72-80
- **Magic Attack**: 80-88
- **Magic Defense**: 72-80
- **Speed**: 72-88
- **Accuracy**: 84-92
- **Evasion**: 76-84
- **Critical**: 64-72

#### Late Enemies (Act 4+)
- **HP**: 400-500
- **Attack**: 96-104
- **Defense**: 88-96
- **Magic Attack**: 96-104
- **Magic Defense**: 88-96
- **Speed**: 88-104
- **Accuracy**: 92-100
- **Evasion**: 84-92
- **Critical**: 72-80

#### Bosses
- **HP**: 2-3x normal enemy HP
- **Offensive Stats**: +8-16 to Attack/Magic Attack
- **Accuracy**: Up to 104
- **Evasion**: Up to 96
- **Critical**: 80-88

---

## Equipment Progression

### Equipment Tiers and Bonuses

Characters have **4-5 equipment slots**:
- Weapon (primary ATK/MATK boost)
- Armor (primary DEF/HP boost)
- Accessory 1 & 2 (mixed stats or utility)
- Optional: Helmet/Shield (specialized defense)

| Tier | HP Bonus | ATK/MATK Bonus | DEF/MDEF Bonus | ACC/EVA/CRIT Bonus | Total Power |
|------|----------|----------------|----------------|-------------------|-------------|
| **Starter (Tier 0)** | 0 | 0 | 0 | 0 | 100% baseline |
| **Common (Tier 1)** | +15-20 | +8 | +8 | +4 | ~110% |
| **Rare (Tier 2)** | +30-40 | +16 | +16 | +8 | ~120% |
| **Epic (Tier 3)** | +50-60 | +24 | +24 | +12 | ~130% |

### Rarity Distribution by Act
- **Acts 1-2**: Common and Rare drops
- **Acts 3-4**: Rare and Epic drops
- **Boss rewards**: Guaranteed higher tier

### Example: Physical Attacker Full Progression

**Starting Stats:**
- HP: 270, ATK: 80, DEF: 64, ACC: 88, CRIT: 88

**With Full Epic Gear (4 slots):**
- HP: 270 + 60 = **330**
- ATK: 80 + 24 = **104**
- DEF: 64 + 24 = **88**
- ACC: 88 + 12 = **100**
- CRIT: 88 + 36 = **124** (assuming 3 pieces boost crit)

**Damage Comparison:**
- Early game vs DEF 60 enemy: 80 - 30 = **50 damage**
- Late game vs DEF 80 enemy: 104 - 40 = **64 damage** (~28% increase)

**Total Power Growth:** Approximately **30% over a full run**

---

## Combat Formulas

### 1. Damage Formula

```
Damage = Attacker's Attack - (Defender's Defense / 2)
```

**For Magic Damage:**
```
Magic Damage = Attacker's Magic Attack - (Defender's Magic Defense / 2)
```

**Critical Hit Damage:**
```
Critical Damage = Base Damage × 1.25
```

**Key Properties:**
- Defense has diminishing returns (halved effectiveness)
- Attack scaling is linear
- Simple and predictable for balance

---

### 2. Hit Rate Formula

```
Hit Rate = 95 + (Accuracy - Evasion) × 0.5
Minimum: 75%
Maximum: 99%
```

**Design Philosophy:**
- **95% baseline** when stats are equal
- **Every 2 points** of stat difference = **1% hit rate change**
- **75% floor** prevents frustration (still hit 3/4 attacks)
- **99% ceiling** maintains tension (can always miss)

#### Hit Rate Examples

| Attacker ACC | Defender EVA | Difference | Calculation | Final Hit Rate |
|--------------|--------------|------------|-------------|----------------|
| 80 | 80 | 0 | 95 + (0 × 0.5) | **95%** |
| 80 | 88 | -8 | 95 + (-8 × 0.5) = 91% | **91%** |
| 96 | 72 | +24 | 95 + (24 × 0.5) = 107% | **99%** (capped) |
| 72 | 96 | -24 | 95 + (-24 × 0.5) = 83% | **83%** |
| 80 | 120 | -40 | 95 + (-40 × 0.5) = 75% | **75%** (floor) |
| 100 | 60 | +40 | 95 + (40 × 0.5) = 115% | **99%** (capped) |

#### Practical Scenarios

**Average vs Average:**
- ACC 88 vs EVA 80 = 95 + (8 × 0.5) = **99% hit rate**

**Low Accuracy vs High Evasion:**
- ACC 80 vs EVA 88 = 95 + (-8 × 0.5) = **91% hit rate**
- Still comfortable, only miss ~1 in 11 attacks

**High Accuracy vs Low Evasion:**
- ACC 96 vs EVA 72 = 95 + (24 × 0.5) = **99% hit rate** (capped)
- Effectively guaranteed hits

---

### 3. Critical Rate Formula

```
Crit Rate = 10 + (Attacker Crit - Defender Crit) × 0.5
Minimum: 2%
Maximum: 50%
```

**Design Philosophy:**
- **10% baseline** when stats are equal (1 in 10 attacks)
- **Every 2 points** of stat difference = **1% crit rate change**
- **2% floor** keeps crits possible even against resistant enemies
- **50% ceiling** prevents crit-stacking from dominating (with 1.25x multiplier)

#### Critical Rate Examples

| Attacker Crit | Defender Crit | Difference | Calculation | Final Crit Rate |
|---------------|---------------|------------|-------------|-----------------|
| 80 | 80 | 0 | 10 + (0 × 0.5) | **10%** |
| 88 | 64 | +24 | 10 + (24 × 0.5) = 22% | **22%** |
| 64 | 88 | -24 | 10 + (-24 × 0.5) = -2% | **2%** (floor) |
| 100 | 60 | +40 | 10 + (40 × 0.5) = 30% | **30%** |
| 124 | 72 | +52 | 10 + (52 × 0.5) = 36% | **36%** |
| 124 | 48 | +76 | 10 + (76 × 0.5) = 48% | **48%** |
| 88 | 176 | -88 | 10 + (-88 × 0.5) = -34% | **2%** (floor) |

#### Practical Scenarios

**Early Game (Average Stats):**
- CRIT 76 vs Enemy CRIT 60 = 10 + (16 × 0.5) = **18% crit rate**
- Roughly 1 in 5-6 hits crits

**Late Game (High Crit Build):**
- CRIT 112 vs Enemy CRIT 72 = 10 + (40 × 0.5) = **30% crit rate**
- Roughly 1 in 3 hits crits

**Crit-Resistant Boss:**
- CRIT 100 vs Boss CRIT 88 = 10 + (12 × 0.5) = **16% crit rate**
- Still possible to crit, but less reliable

**Low Crit Character:**
- CRIT 64 vs Enemy CRIT 80 = 10 + (-16 × 0.5) = **2% crit rate**
- Almost never crits

---

## Expected DPS with Critical Hits

Since critical damage is 1.25x, here's how crit rate affects average damage:

| Crit Rate | Average Damage Multiplier | Effective DPS Increase |
|-----------|--------------------------|----------------------|
| 0% | 1.000x | 0% |
| 10% | 1.025x | +2.5% |
| 20% | 1.050x | +5% |
| 30% | 1.075x | +7.5% |
| 40% | 1.100x | +10% |
| 50% | 1.125x | +12.5% |

**Interpretation:**
- A fully optimized crit build gives ~12.5% more damage than no crit investment
- Strong enough to be worthwhile, not so strong it dominates
- Balanced compared to investing in raw Attack stat

---

## Character Archetypes

### Example: Crit-Focused Striker
- **HP**: 250
- **Attack**: 80
- **Defense**: 64
- **Speed**: 88 (goes first)
- **Accuracy**: 96 (rarely misses)
- **Evasion**: 80
- **Critical**: 88 (high crit chance)

**Role:** Glass cannon that aims to crit frequently and goes first

---

### Example: Evasion Tank
- **HP**: 300
- **Attack**: 72
- **Defense**: 72
- **Speed**: 64
- **Accuracy**: 80
- **Evasion**: 88 (hard to hit)
- **Critical**: 64

**Role:** Dodges attacks and soaks damage with high HP/DEF

---

### Example: Accurate Mage
- **HP**: 260
- **Attack**: 72
- **Magic Attack**: 80
- **Defense**: 64
- **Magic Defense**: 72
- **Speed**: 76
- **Accuracy**: 96 (spells rarely miss)
- **Evasion**: 76
- **Critical**: 76

**Role:** Reliable magic damage dealer

---

### Example: Crit-Resistant Tank
- **HP**: 300
- **Attack**: 76
- **Defense**: 72
- **Speed**: 64
- **Accuracy**: 84
- **Evasion**: 72
- **Critical**: 88 (enemies less likely to crit them)

**Role:** Takes hits and prevents enemy crits

---

## Equipment Design Examples

### Weapons

**Dagger (Common)**
- +8 Attack
- +8 Accuracy
- +8 Critical

**Greatsword (Rare)**
- +20 Attack
- +0 Accuracy
- +4 Critical
- -4 Speed

**Bow (Epic)**
- +16 Attack
- +16 Accuracy
- +8 Critical

**Staff (Rare)**
- +20 Magic Attack
- +12 Accuracy
- +8 Magic Defense

---

### Armor

**Leather Armor (Common)**
- +8 Defense
- +8 Evasion
- +15 HP

**Heavy Plate (Rare)**
- +20 Defense
- -8 Evasion
- +40 HP
- -8 Speed

**Mage Robes (Rare)**
- +8 Defense
- +16 Magic Defense
- +30 HP

---

### Accessories

**Lucky Charm (Epic)**
- +12 Critical
- +8 Evasion
- -8 Defense

**Focus Band (Rare)**
- +12 Accuracy
- +8 Critical
- +8 Speed

**Guardian Amulet (Epic)**
- +12 to all Defenses
- +50 HP
- -8 Speed

**Swift Boots (Common)**
- +12 Speed
- +8 Evasion

---

## Additional Design Considerations

### Status Effects and Modifiers

**Accuracy/Evasion Modifiers:**
- **Blind**: -20% hit rate
- **Focus**: +10% hit rate
- **Smoke Bomb**: +15% evasion to all allies

**Critical Modifiers:**
- **Exploit Weakness**: +20% crit rate when hitting elemental weakness
- **Assassinate**: 100% crit rate if attacking before enemy has acted
- **Focus Buff**: +15% crit rate for 3 turns
- **Fortify Buff**: +20 critical defense for 3 turns

---

### Skill-Specific Accuracy

Some skills could override normal accuracy:

- **Wide Swing**: -10% accuracy, hits all enemies
- **Precise Strike**: +15% accuracy, single target
- **Sure Shot**: Always 99% hit rate regardless of stats
- **Reckless Attack**: +20% crit rate, -20% accuracy

---

### Alternative Progression Systems

Since there's no leveling or SP:

1. **Passive abilities from equipment**
   - Life steal (heal 10% of damage dealt)
   - Counterattack (20% chance to counter physical attacks)
   - First Strike (always go first in battle)

2. **Break system** (like Octopath)
   - Enemies have shield points
   - Breaking creates vulnerability windows
   - Broken enemies take bonus damage and can't act

3. **Buff/debuff economy**
   - Make buffs/debuffs powerful and central to strategy
   - Stacking buffs could be a major power source

4. **Powerful consumables**
   - Battle items that provide significant power spikes
   - Limited quantity forces strategic use

---

## Balance Summary

### Power Curve
- **Starting power**: 100% (characters begin viable)
- **Ending power**: ~130% (modest growth over full run)
- **Growth rate**: Approximately 30% total increase

### Hit Rate Comfort Zone
- **Typical hit rates**: 91-99%
- **Worst case**: 75% (still functional)
- **Best case**: 99% (always slight risk)

### Critical Hit Balance
- **Typical crit rates**: 10-20%
- **High investment**: 30-40%
- **Maximum possible**: 50%
- **DPS increase from crits**: 2.5% to 12.5%

### Stat Investment Value
All stats provide meaningful but balanced benefits:
- **Attack/Defense**: Direct damage increase/reduction
- **Accuracy/Evasion**: Reliability in combat
- **Critical**: Damage variance and burst potential
- **Speed**: Turn order advantage
- **HP**: Survival and consistency

---

## Implementation Pseudocode

### Damage Calculation
```
function calculateDamage(attacker, defender):
    baseDamage = attacker.attack - (defender.defense / 2)

    if (rollHit(attacker, defender)):
        if (rollCrit(attacker, defender)):
            return baseDamage * 1.25
        else:
            return baseDamage
    else:
        return 0  // Miss
```

### Hit Rate Check
```
function rollHit(attacker, defender):
    hitRate = 95 + (attacker.accuracy - defender.evasion) * 0.5
    hitRate = clamp(hitRate, 75, 99)

    roll = random(1, 100)
    return roll <= hitRate
```

### Critical Rate Check
```
function rollCrit(attacker, defender):
    critRate = 10 + (attacker.critical - defender.critical) * 0.5
    critRate = clamp(critRate, 2, 50)

    roll = random(1, 100)
    return roll <= critRate
```

---

## Testing Checklist

### Balance Tests
- [ ] Early game enemies feel challenging but fair
- [ ] Late game enemies remain threatening even with good gear
- [ ] Bosses require strategy, not just stat checks
- [ ] All character archetypes are viable
- [ ] No single stat dominates all others

### Feel Tests
- [ ] Hit rates feel comfortable (rarely miss streaks)
- [ ] Crits feel exciting but not overwhelming
- [ ] Equipment upgrades feel impactful
- [ ] Power progression feels smooth
- [ ] Combat outcomes feel fair, not random

### Edge Case Tests
- [ ] Maximum evasion vs minimum accuracy
- [ ] Maximum critical vs minimum critical defense
- [ ] Debuffed characters remain functional
- [ ] Buffed enemies aren't impossible
- [ ] Speed ties are handled correctly

---

## Conclusion

This stat system provides:

1. **Predictable scaling** - 30% power growth is easy to balance around
2. **Comfortable gameplay** - High hit rates prevent frustration
3. **Build diversity** - Multiple viable stat focuses
4. **Roguelike-friendly** - No leveling needed, equipment drives progression
5. **Easy to tune** - Linear formulas with clear bounds

The narrow power band (100-130%) makes it much easier to design encounters compared to traditional RPGs where characters might grow 10x stronger through leveling. Every enemy can be threatening with proper design, and player skill/strategy matters more than raw stats.
