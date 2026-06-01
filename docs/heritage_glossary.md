# Heritage Glossary — CampanileOps

*Terminology reference for contributors who didn't grow up climbing bell towers*

Last updated: 2026-05-28 (Lena finally pushed her edits, only took her 6 weeks)
Tracked in: #docs-sprint, CAMP-114

---

If you're touching the scheduling engine or the swing-profile renderer and you have no idea what a "baldachin" is, this file is for you. Read it. All of it. Yes, including the obscure ones at the bottom. Riku nearly shipped a resonance-dampening bug because he didn't know what a deadstroke mechanism was. Don't be Riku.

---

## A

**Accroche**
The point of attachment between the bell's crown staple and the headstock. Not interchangeable with "mounting point" — please don't use that phrase in code comments. See `bell.AttachmentGeometry` in the model layer. The accroche geometry affects swing arc calculation directly.

**Argent (fonderie)**
Foundry silver — refers to the alloy composition tier used in historical Central European bells. Appears in our provenance import fields. Not to be confused with the heraldic usage. If a bell record has `alloy_class: "argent"` it means something specific. Markus added this, ask him if confused.

---

## B

**Baldachin**
The ornamental canopy or housing structure built over a bell installation, typically in open campanile towers. In CampanileOps this matters because baldachin geometry affects acoustic modeling — a partially enclosed bell behaves differently from a free-hanging one. The `HousingType` enum has `BALDACHIN`, `OPEN_FRAME`, `ENCLOSED_LOFT`, and `PARTIAL_SCREEN`. Don't collapse these into a boolean "has_cover" field, someone tried that in v0.4 and we had to roll it back.

Related: `acoustic_profile.housing_correction_factor`

**Battant**
French for clapper (internal striker). Used specifically in the French and Belgian carillon tradition. In our data model, `battant` is the preferred field name on `FrenchHeritageBell` objects specifically because the Belgian clients asked for it and Céline said we had to respect the terminology. Makes sense honestly.

Distinct from: *clapper* (general English usage), *Klöppel* (German), *batacchio* (Italian). All of these appear in import files. The normalizer handles them — don't hardcode any one term in your UI layer.

**Bell-pit**
The excavated or constructed depression beneath a swinging bell installation allowing the clapper full travel without structural interference. Not always present in tower installations but critical for ground-frame carillons. Appears in `InstallationGeometry.clearance_depth`. If this value is null it usually means someone was lazy with the survey data, not that there's no bell-pit. CAMP-88 is still open on this.

---

## C

**Canoneering frame** *(also: canon frame, Kanonenrahmen)*
The structural support frame specifically designed to hold bells in a non-swinging, fixed position for chime or carillon use. The bell is stationary; only the clapper moves. Critical distinction from a swinging frame. In CampanileOps:

- `FrameType.CANON` → bell is fixed, electrically or mechanically struck
- `FrameType.SWING` → bell swings, clapper strikes by inertia
- `FrameType.FULL_CIRCLE` → English full-circle change ringing

Getting this wrong cascades into broken motor torque profiles, wrong swing simulation, incorrect heritage classification. I've filed this under "things that will ruin your month if you mess them up." Do not guess. Ask the survey data.

**Carillon**
A minimum of 23 bells playable from a keyboard (baton console) or MIDI interface. Technically 15 bells is a "chime" not a carillon but I have spent years arguing this with clients who call their 18-bell installation a carillon because their city charter says so. We have a `classification_override` flag for exactly this reason. The World Carillon Federation definition is what we use internally regardless of what the client calls it.

**Chape**
The loop or fitting at the top of a clapper by which it's suspended inside the bell. Wear patterns on the chape affect strike timing. We track this in `ClapperCondition.chape_wear_index` — values above 0.7 should trigger a maintenance flag. Theodoros added the wear model in sprint 19 and it's actually pretty solid, use it.

**Clapper**
The internal striker. Seems obvious but there are about eleven words for this across the languages we deal with. The canonical field in our data model is `clapper` (English). The normalizer maps all regional variants to this. See also: *battant*, *Klöppel*, *badajo* (Spanish, shows up in South American heritage records).

Fun fact nobody asked for: historically clappers were occasionally removed from bells to silence them during wartime or civil unrest. This appears in provenance records as `muted_period` with a date range. Don't delete those records, they're historically significant.

---

## D

**Deadstroke mechanism**
A clapper arrest mechanism that catches the clapper immediately after strike, preventing it from rebounding and producing a second (ghost) strike. Critical for carillon play where rapid note sequences are required. Without a deadstroke, fast passages are physically impossible.

In CampanileOps, `StrikeProfile.deadstroke_enabled` controls whether the playback engine simulates arrested rebound. If this is false on a bell marked as carillon-capable, that's a data integrity issue, not a feature flag. Riku's infamous bug was marking all restored Belgian bells as `deadstroke_enabled: false` after a migration. The playback demos sounded absolutely terrible. See PR #441 for the hotfix.

**Dent**
Not damage — a *dent* is a specific tone, one of the partials (overtones) of a bell. Every bell has a defined dent profile: hum, prime, tierce, quint, nominal. The nominal is what we call the "pitch" colloquially. When clients ask why two bells "in the same key" sound different, it's usually the dent structure. Elspeth wrote a good internal explainer on this, ask her or check the wiki (it's the page that has the spectrogram example).

---

## F

**Faussebourdon**
An older tuning technique creating a slightly flat third — appears in pre-1850 European bells. Relevant to our pitch-display logic: we don't "correct" historical tuning to equal temperament in the UI, we display it accurately with a `tuning_system` annotation. If you find code that rounds historical pitch to nearest semitone, that's a bug. See CAMP-102.

**Fonte (Italian) / Fonte (Portuguese)**
Foundry provenance field. Appears in Italian and Brazilian import datasets with slightly different semantics — Italian `fonte` is strictly foundry name, Brazilian usage sometimes includes the casting workshop separately from the foundry house. The import mapper handles this but it's fragile. TODO: ask Rodrigo if the São Paulo dataset is still an issue here, last I checked it was.

---

## G

**Giogo**
Italian: the headstock or yoke to which a bell is mounted. If you're importing Italian campanile survey records this will show up constantly. Maps to `Bell.headstock_assembly` in our model. The giogo geometry is what determines swing arc and affects motor sizing calculations for electrification projects. Don't drop this field during normalization, I've seen it happen.

---

## H

**Headstock**
The horizontal beam or casting to which the bell's crown is attached, acting as the pivot point for swing. The headstock's center of mass relative to the bell's center of mass determines the swing dynamics. We model this in `SwingDynamics.headstock_offset`. 

Different regional traditions use wildly different headstock shapes — English headstocks are very different from Dutch ones, and this actually matters for motor torque calculations. If `headstock_type` is null in the import data, ping whoever owns the survey.

---

## K

**Klöppel**
German for clapper. Shows up in German, Austrian, and Swiss survey data. Normalizes to `clapper` in our model. The compound `Klöppelgewicht` (clapper weight) maps to `clapper.mass_kg`. Yes I know the field name is English and the source term is German, this was a decision made at 2am in February 2024 and we're not changing it now.

---

## M

**Mouton**
The traditional French/Belgian term for the wooden or cast headstock, specifically in the swinging bell tradition. In older instruments this is literally carved oak. Relevant to our `material_heritage` tracking — `mouton: true` on a headstock record means it's original period hardware and affects conservation flags.

---

## N

**Nominale**
Italian/musicological term for the nominal partial — the "named note" of a bell, typically one octave above the hum tone. What most people mean when they say a bell is "in E-flat." Our pitch field stores the nominal by default. This trips up people expecting the strike note (which is actually a minor third below the nominal in most western bells). See also: *dent*, *strike note*.

---

## R

**Roue**
French: the wheel. The large wooden or metal wheel attached to the headstock in full-circle ringing bells that allows complete 360° rotation. Mostly English tradition but appears in some French installations. In our model, `Bell.swing_type: FULL_CIRCLE` implies a roue is present. If the bell has a roue geometry on record, the swing simulation uses a completely different physics model — make sure you're not accidentally applying the partial-swing model to full-circle bells. This was CAMP-77 and it was a mess.

---

## S

**Sonnerie**
A programmed sequence of bell strokes, either mechanical (barrel-and-pin) or digital. The sonnerie schedule is one of the core scheduling primitives in CampanileOps. `Sonnerie.trigger_type` can be `CLOCK`, `MANUAL`, `CALENDAR_EVENT`, or `MIDI_IN`. Don't add more trigger types without opening a discussion first — last time someone just added one without telling anyone it broke the conflict-resolution logic in the scheduler. You know who you are.

**Strike note**
The perceived pitch of a bell as heard by a listener — typically a minor third below the nominal partial due to psychoacoustic reinforcement of the tierce partial. Not the same as the nominal. Not the same as any individual partial. The strike note is perceptual and we compute it, not measure it. `Bell.computed_strike_note` is derived, don't store it as gospel.

---

## T

**Tierce**
One of the five primary partials of a bell (along with hum, prime, quint, and nominal). The tierce is a minor third above the prime and heavily influences the perceived character of the bell. In well-tuned bells this should be a true minor third. In historical bells it's often slightly off. We track all five partials in `Bell.partial_profile` — don't flatten this to a single pitch value, ever.

**Tintinnabulum** *(pl. tintinnabula)*
A small bell or bell cluster, often liturgical in origin. Appears in Catholic church records. In our provenance system, installations classified as `tintinnabulum` follow different conservation guidelines than full campanile installations. Lena handles most of the data for these, ask her if you're confused about the classification criteria. She's been cataloguing Vatican-adjacent records for three years now and she knows more than any of us.

---

## W

**Wheel** 
See *Roue*. English term. Some UK survey data uses this. Same thing.

---

## Notes and complaints

- This glossary does NOT cover tuning systems in depth — that's a separate document that Theodoros is allegedly writing. I'll believe it when I see it.
- If you add a term, add it in alphabetical order. I will not merge PRs that aren't alphabetically ordered. I'm tired.
- Some of these definitions are my own paraphrasing. If you think I got something wrong, open an issue instead of just quietly changing it — context matters and I probably had a reason.
- 종소리 sounds better in Korean. 종탑 is campanile. I just think about this sometimes.