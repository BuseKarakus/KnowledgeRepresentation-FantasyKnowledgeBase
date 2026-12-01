# Competency question evaluation (OWL / HermiT)

| CQ | DL query | Saved as class | Expected (Table 1) | OWL result | Match? |
|----|----------|----------------|--------------------|------------|--------|
| CQ3/16 | `:canBeWieldedBy value :Wizard` | CQ16_WizardWeapons | Catalyst, Staff | Catalyst, Staff (+ subclass of MagicFocus) | ✅ |
| CQ15 | `:Race and not (:canBe value :Hero)` | CQ15_NonHeroRace | No | Kobold among 7 non-hero races; absent from HeroCapableRace (needs closure axioms) | ✅ |
| CQ17 | `:NightVisionRace` | – | Dragonborn, Dwarf, Drow, Tiefling, Goblin | Dragonborn, Drow, Dwarf, Goblin, Tiefling (race part) | ✅ |
| CQ19 | `:HybridClass` | – | Artificer, Warlock, Sorcerer | Artificer, Sorcerer, Warlock | ✅ |
| CQ20 | `:HeroCapableRace and :CaveDwellingRace` | CQ20_HeroCaveRace | Human | Human | ✅ |
| CQ21 | `:FlyingHeroRace` | – | Fae | Fae | ✅ |
| CQ22 | `:CharacterClass and (:classCanDeal value :Light)` | CQ22_LightDamageClass | Cleric, Monk | 8 classes (Artificer, Bard, Cleric, Druid, Monk, Sorcerer, Warlock, Wizard): over-approximation, Magic attack applies every element. Via magic source only (`:CharacterClass and (:drawsPowerFrom some (:channels value :Light))`, CQ22b_DivineLightClass): Cleric, Monk | ⚠️ partial |
| CQ23 | `:Race and (:livesFor some (:livesLongerThan value :Long)) and (:moves some (:fasterThan value :Slow))` | CQ23_LongLivedFastRace | Elf, Drow, Fae | Drow, Elf, Fae (via transitive livesLongerThan/fasterThan) | ✅ |
| CQ24 | `:EnemyOnlyRace` / CQ15_NonHeroRace | – | Drow, Orc, Goblin, Lizardfolk, Kobold, Siren, Giant | Drow, Giant, Goblin, Kobold, Lizardfolk, Orc, Siren | ✅ |
| CQ26 | (not expressible without closure, open world) | – | Fighter, Ranger, Barbarian, Rogue, Paladin | not answerable under OWA (needs LP / NAF) | ❌ expected |
| CQ27 | `:InvalidCharacter` | – | Malrik | Malrik (Elara, Thorin not classified) | ✅ |

Reasoning time (HermiT, full KB incl. CQ classes): 442 ms

# Datalog (Nemo 0.10.1) results

| CQ | Rule / predicate | Datalog result | Match? | vs OWL |
|----|------------------|----------------|--------|--------|
| CQ15/24 | enemyOnlyRace(?R) :- race(?R), ~heroCapableRace(?R) | drow, giant, goblin, kobold, lizardfolk, orc, siren | ✅ | same, but no closure axioms needed (NAF) |
| CQ17 | nightVisionRace | dragonborn, drow, dwarf, goblin, tiefling | ✅ | same |
| CQ19 | hybridClass | artificer, sorcerer, warlock | ✅ | same |
| CQ20 | cq20 | human | ✅ | same |
| CQ21 | flyingHeroRace | fae | ✅ | same |
| CQ22 | classCanDealPrecise(?K, light) | cleric, monk | ✅ | OWL over-approximated (8); LP fixes it with NAF |
| CQ23 | cq23 (recursive longerLived/faster) | drow, elf, fae | ✅ | same |
| CQ26 | cq26(?K) :- characterClass(?K), ~elementalDamageClass(?K) | barbarian, fighter, paladin, ranger, rogue | ✅ | OWL could not answer (open world) |
| CQ27 | invalidCharacter (general: ~canWield) | malrik | ✅ | same; LP rule is general for all classes |

Datalog reasoning time: ~96 ms total (≈94 ms data import, ~1 ms reasoning).
