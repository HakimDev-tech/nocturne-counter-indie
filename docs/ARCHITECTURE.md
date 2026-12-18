# Architecture Technique — Nocturne Counter

## Principes
- **Séparation stricte UI / Simulation / Données** (compatible Desktop léger et tests rapides).
- **Architecture orientée signaux (Godot 4) :**
  - `core/game_state.gd` : machine d'états (`NIGHT_START`, `CUSTOMER_IN`, `SCAN_PHASE`, `PAYOUT`, `EVENT`, `GAME_OVER`).
  - `systems/deck_engine.gd` : pioche, défausse, synergies de cartes/religions.
  - `systems/customer_generator.gd` : génération pondérée selon la nuit et la seed.
  - `systems/audio_director.gd` : mixage SFX courts, tension progressive, mute/accessibility.
  - `data/*.json` : définitions de cartes, clients, anomalies, quotas.

## Sauvegarde & Télémétrie locale
- Sauvegarde de run en JSON local + seed reproductible pour partager des défis sur Threads/Discord.
