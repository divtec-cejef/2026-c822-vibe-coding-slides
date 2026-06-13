# Slides — Introduction au vibe coding (C822, 15 juin 2026)

Présentation HTML auto-portée pour la séance d'introduction au vibe coding du **15 juin 2026** (C822 · ESIG · SFA).

🚀 **Voir les slides** : [https://divtec-cejef.github.io/2026-c822-vibe-coding-slides/](https://divtec-cejef.github.io/2026-c822-vibe-coding-slides/)

📚 **Chapitre GitBook** : [Vibe coding — C822](https://divtec.gitbook.io/esig/c822-projet-informatique-collaboratif/vibe-coding)

## Stack technique

- HTML / CSS / JavaScript pur, single-file (`index.html`)
- [anime.js v4.4.1](https://animejs.com/) self-hosté dans `libs/anime/`
- Polices Bricolage Grotesque + Geist + Geist Mono self-hostées en woff2 dans `libs/fonts/`
- 1 vidéo en iframe YouTube embed (`youtube-nocookie.com`, sous-titres FR auto)

## Navigation clavier

| Touche | Action |
|--------|--------|
| `→` / `Espace` / `PageDown` | Slide suivante (ou beat suivant sur S3, S5) |
| `←` / `PageUp` | Slide précédente |
| `↑` / `O` | Vue d'ensemble (toutes les stations) |
| `↓` / `Esc` | Replay l'animation de la slide courante |
| `#s5` dans l'URL | Deep-link sur la slide 5 |
| Clic sur un point du HUD | Saut direct à une slide |

## Contenu — 10 stations

1. **Hook** — « Vous ne tapez plus le code. Vous le dirigez. »
2. **Les chiffres** — Compteurs animés Stack Overflow 2025 (84 % / 51 % / 29 %)
3. **Tweet original** — Mockup du tweet Karpathy + bio + traduction phrase par phrase
4. **Le piège** — Code flou + grand point d'interrogation + stat 66 %
5. **Histoire vraie** — Timeline du crash Replit / SaaStr (4 beats)
6. **Claude Code** — Vidéo annonce officielle Anthropic (février 2025)
7. **Rules, Not Vibes** — 5 cartes : CLAUDE.md / Git Flow / Tests+Actions / Vous / Zéro secret
8. **Stack** — Diagramme animé WebStorm → Claude Code → GitHub → Site live
9. **Mission** — Checklist à 16h15 + timer
10. **Allons-y** — Transition vers le live

## Lancer en local (alternative à Pages)

```bash
python3 -m http.server 8765
```

Puis ouvrir http://localhost:8765 dans Brave en plein écran (F11 / ⌃⌘F).

> Connexion internet requise pour la vidéo embarquée de S6 (iframe YouTube). Si Internet déconne en classe, fallback texte dans le script de présentation (repo ressources, section « Filet de secours »).

## Source de la vidéo embarquée

| Slide | Vidéo embed | Durée | Source |
|-------|-------------|-------|--------|
| 6 | `AJpK3YTTKZ4` | 3:54 (entière) | [Introducing Claude Code](https://www.youtube.com/watch?v=AJpK3YTTKZ4) — Anthropic, 24 février 2025 |

## Vérification factuelle

Toutes les affirmations chiffrées ont été vérifiées contre les sources :

- Stack Overflow Developer Survey 2025 (49 000 répondants, 84 % / 51 % / 66 % / 29 %)
- Tweet original Karpathy, 02.02.2025 (texte vérifié mot à mot via ThreadReader)
- Incident Replit / SaaStr, juillet 2025 (Tom's Hardware, Fortune, AI Incident Database #1152)
- Annonce Claude Code Anthropic, 24.02.2025
- Comptage live des brasseries CH via Overpass : 271 éléments

## Sources et ressources complètes

Code source pédagogique préparé par Steve Fallet (SFA) pour le cours **C822 — Projet informatique collaboratif**.

Repo de référence (script de présentation, modèles `CLAUDE.md`, prompts copier-coller, mission « Brasseries CH ») : [`fallinov/ESIG`](https://github.com/fallinov/ESIG/tree/main/822/seances/2026-06-15-vibe-coding).
