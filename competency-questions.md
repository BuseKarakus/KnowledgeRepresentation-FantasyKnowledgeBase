# Competency question evaluation (OWL / HermiT)

| CQ | DL query | Saved as class | Expected (Table 1) | OWL result | Match? |
|----|----------|----------------|--------------------|------------|--------|
| CQ1 (new) | `:DamageType and (inverse :canInflict value :Elara)` (Elara = Drow Wizard with Staff) | CQ1_DrowWizardStaffDamage | Fire, Ice, Electric | all 7 elements: over-approximation, Staff deals Magic and Magic applies every element (same cause as CQ22). Via magic source only (`:DamageType and inverse(:channels) some (inverse(:drawsPowerFrom) some (inverse(:hasClass) value :Elara))`, CQ1b_DrowWizardMagicDamage): Electric, Fire, Ice | ⚠️ partial |
| CQ3/16 | `:canBeWieldedBy value :Wizard` | CQ16_WizardWeapons | Catalyst, Staff | Catalyst, Staff (MagicFocus inferred as subclass of the query class, not equivalent) | ✅ |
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
| CQ2 (new) | `:SpecialMovementRace` | – | Fae, Kobold, Mermaid, Siren | Fae, Kobold, Mermaid, Siren (also inferred: FlyingHeroRace ⊑ SpecialMovementRace) | ✅ |

Reasoning time (HermiT 1.4.3, KB incl. CQ classes, before CQ1/CQ1b were added): 459 ms. Consistent, no unsatisfiable classes (re-checked with HermiT after adding CQ1/CQ1b on 2026-12-06).

Total: OWL 10/13 (CQ1, CQ22 partial; CQ26 not answerable).

# Datalog (Nemo 0.10.1) results

| CQ | Rule / predicate | Datalog result | Match? | vs OWL |
|----|------------------|----------------|--------|--------|
| CQ1 (new) | cq1 via canInflictPrecise (NAF ~magicAttack) | electric, fire, ice | ✅ | OWL over-approximated (7); plain canInflict in LP over-approximates too |
| CQ15/24 | enemyOnlyRace(?R) :- race(?R), ~heroCapableRace(?R) | drow, giant, goblin, kobold, lizardfolk, orc, siren | ✅ | same, but no closure axioms needed (NAF) |
| CQ17 | nightVisionRace | dragonborn, drow, dwarf, goblin, tiefling | ✅ | same |
| CQ19 | hybridClass | artificer, sorcerer, warlock | ✅ | same |
| CQ20 | cq20 | human | ✅ | same |
| CQ21 | flyingHeroRace | fae | ✅ | same |
| CQ22 | classCanDealPrecise(?K, light) | cleric, monk | ✅ | OWL over-approximated (8); LP fixes it with NAF |
| CQ23 | cq23 (recursive longerLived/faster) | drow, elf, fae | ✅ | same |
| CQ26 | cq26(?K) :- characterClass(?K), ~elementalDamageClass(?K) | barbarian, fighter, paladin, ranger, rogue | ✅ | OWL could not answer (open world) |
| CQ27 | invalidCharacter (general: ~canWield) | malrik | ✅ | same; LP rule is general for all classes |
| CQ2 (new) | specialMovementRace (two rules = union) | fae, kobold, mermaid, siren | ✅ | same |

Datalog reasoning time: ~63 ms total (~1 ms reasoning) measured on the KB with 687 derived facts; with the CQ1 rules the KB derives 698 facts (re-measure timing on the same laptop).

Total: Datalog 13/13 (CQ3/16 is a direct lookup of canWield(wizard, ?W)).
