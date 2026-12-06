# Notes for the report (discussion, RQs, evaluation)

## RQ1 – Inheritance via property chains
- Chains used: hasRace∘hasAbility ⊑ hasInnateAbility; hasRace∘naturalHabitat ⊑ livesIn;
  wields∘deals∘applies and hasClass∘drawsPowerFrom∘channels ⊑ canInflict;
  canWield∘deals∘applies and drawsPowerFrom∘channels ⊑ classCanDeal.
- CQ19 (HybridClass) is a strong example: 2 chains + 3 defined classes (PhysicalDamageClass, ElementalDamageClass, HybridClass) -> Artificer, Sorcerer, Warlock. Exact match.
- **Over-approximation (CQ22):** `classCanDeal value Light` returns 8 classes instead of Cleric, Monk. Cause: Staff/Catalyst deal the "Magic" attack type, and Magic `applies` every elemental damage type, so the weapon path makes every magic-focus class reach every element. Chains cannot express "the element depends on the caster's magic source" (that would need a rule combining two paths, i.e. intersection of chain results, which OWL cannot express). Restricting to the magic-source path (`drawsPowerFrom some (channels value Light)`, CQ22b) gives exactly Cleric, Monk. Same effect for Wizard: inferred to deal all 7 elements, not just Fire/Ice/Electric. In LP this is easy: deals(C,D) :- canWield(C,W), deals(W,magic), drawsPowerFrom(C,S), channels(S,D).
- **New CQ1 (Drow Wizard with Staff -> Fire, Ice, Electric)** has the same over-approximation at character level: canInflict gives Elara all 7 elements in OWL and in plain Datalog. OWL workaround: CQ1b (magic path only, inverse chain to Elara) = Electric, Fire, Ice. LP: canInflictPrecise with ~magicAttack, cq1 = electric, fire, ice.
- Transitivity (livesLongerThan, fasterThan) gives the ordering for CQ23 qualitatively, no numbers.

## RQ2 – Open world vs closed world
- CQ15/CQ24: `Race and not (canBe value Hero)` is empty without closure axioms; with `{Kobold} ⊑ ∀canBe.{Enemy}` (7 races) + AllDifferent it returns the 7 enemy-only races. Take before/after screenshot.
- MartialWeapon ≡ WeaponType ⊓ ¬MagicFocus only gets instances after closing MagicFocus ≡ {Catalyst, Staff} + AllDifferent. Same OWA lesson.
- CQ16 query `canBeWieldedBy value Wizard`: HermiT infers MagicFocus ⊑ CQ16 (both members are wieldable by Wizard), but not equivalence: it can't rule out unknown other weapons (canWield not closed).
- CQ26 (classes with no elemental damage) not answerable in OWL without closing every class's canWield/drawsPowerFrom; trivial with negation-as-failure in LP.
- CQ27: Malrik (Drow Wizard wielding a Sword) is classified as InvalidCharacter – detection works because "some MartialWeapon" is positive evidence; it doesn't need closure.

## Design patterns / constructs used
- Value partition: Lifespan ≡ {Short, Average, Long, Eternal}, Speed ≡ {...}
- Closure axioms (canBe only {Enemy}); nominals/enumeration (MagicFocus ≡ {Catalyst, Staff})
- Beyond ALC: nominals (O), inverse (canBeWieldedBy, I), transitive (livesLongerThan/fasterThan), functional (hasRace/hasClass/hasRank, F), qualified cardinality (MultiSourceClass: drawsPowerFrom min 2, Q -> Sorcerer), property chains (R), hasValue.
- Missing values modelled as absent relation, not a "None" individual.
- Disjunction (ALC ⊔): SpecialMovementRace ≡ Race ⊓ (hasAbility value Flying ⊔ hasAbility value UnderwaterBreathing) -> Fae, Kobold, Mermaid, Siren. In Datalog: two rules with the same head (specialMovementRace), same 4 races.
- Removed unused Leadership class / hasLeadership property (ruling type was never asserted for any race). Vocabulary is now 123 domain terms in 14 concept groups (+3 test characters); 15 disjoint top-level classes. CQ11 (leadership) dropped.

## Evaluation
- Reasoning time HermiT: 459 ms on final KB incl. SpecialMovementRace (earlier: 442 ms; 308 ms before defined classes + CQ classes; 71 ms schema only). Consistent, no unsatisfiable classes.
- HermiT infers FlyingHeroRace ⊑ SpecialMovementRace (not asserted): example of automatic classification that LP cannot do.

## Datalog (Nemo 0.10.1, CLI)
- Run: `./nmo kb.rls --print-facts idb`. ~63 ms total (~1 ms reasoning), 687 derived facts before the CQ1 rules; 698 derived facts with them (re-measure timing).
- Step 1: hasInnateAbility rule = OWL chain hasRace∘hasAbility. Same 6 facts.
- Step 4: livesIn / canInflict / classCanDeal rules (two rules per head = disjunction of the two OWL chains). Same over-approximation as OWL: every Staff/Catalyst class gets all 7 elements (Magic applies all). Notable: malrik (Drow Wizard + Sword) canInflict physical, the reasoner happily derives damage for an invalid configuration -> validation must be separate.
- Naming: `true` is a reserved word in Nemo -> MoralAlignment "True Neutral" renamed neutralNeutral.
- Step 5 (LP advantage, RQ1): classCanDealPrecise with NAF `~magicAttack(?T)` removes the over-approximation: wizard -> fire/ice/electric, cleric & monk -> light only, bard/druid -> water/wind, warlock -> dark+physical. Light (CQ22) = exactly cleric, monk. OWL needed a separate hand-written query (CQ22b); LP fixes it in the derived relation itself.
- Step 6: race/class classifications. enemyOnlyRace via NAF `race(?R), ~heroCapableRace(?R)` gives the same 7 races as OWL, but WITHOUT any closure axioms (RQ2 key contrast). hybridClass = artificer, sorcerer, warlock (same as OWL). heroCapable 9, nightVision 5, flyingHero fae: all identical to OWL.
- Step 7: CQ26 answered in LP via NAF (barbarian, fighter, paladin, ranger, rogue) -> impossible in OWL under OWA. invalidCharacter generalised with ~canWield (any class/weapon mismatch). Recursive rules replace owl:TransitiveProperty for the order scales. Overall (with new CQ1/CQ2): LP answers all 13 inference CQs exactly (12 rule-based + CQ3/16 lookup); OWL 10/13 (CQ1 and CQ22 over-approx, CQ26 not answerable).
- LP limitations to discuss: no automatic classification of class hierarchy (subsumption between defined classes like FlyingHeroRace ⊑ HeroCapableRace, CQ20 ⊑ CaveDwellingRace is not inferred, only instances); NAF is non-monotonic (adding facts can retract conclusions); no consistency checking (malrik still gets canInflict facts; disjointness not enforced).
