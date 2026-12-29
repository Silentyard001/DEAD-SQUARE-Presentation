# DEAD SQUARE — Project Overview

## Logline

A multiplayer-first tactical FPS in which soldiers fight across a colossal physical chessboard while teams use legal chess moves to transform the battlefield itself.

## The core experience

Two teams operate simultaneously at different scales.

At the soldier scale, players navigate, scout, fight, defend and contest objectives. At the board scale, teams coordinate legal chess moves that reposition monumental pieces. A move can change physical routes, cover, sightlines, access and danger, forcing both sides to adapt.

The design succeeds only if these layers reinforce one another: the firefight creates pressure around the board, while board decisions meaningfully change how the next firefight unfolds.

## World and visual identity

The intended setting is an ancient monumental stone table inside a vast, dark chamber. The chessboard is a real architectural object, not a miniature arena. Its 8×8 grid is immense; chess pieces rise several storeys and function as structures within the battlefield.

Modern infantry should feel physically small against this architecture without becoming insignificant to the outcome. The atmosphere is solemn, eerie and monumental, grounded in believable stone, scale, lighting and military equipment rather than fantasy spectacle or neon science fiction.

## Design principles

1. **Chess must matter.** A legal move must create a tangible tactical consequence, not just a visual event.
2. **Combat remains continuous.** Players should still have meaningful soldier-level decisions while the board-level game proceeds.
3. **Changes must be legible and fair.** Warnings, evacuation, collision handling and state changes must be understandable and consistent.
4. **Non-chess players must contribute.** The game should communicate options and consequences without requiring advanced chess knowledge.
5. **Both teams retain agency.** Board changes should create decisions and counterplay, not arbitrary punishment.

## First proof milestone

The first technical proof should be deliberately narrow: one Rook, a compact greybox board area, a legal non-capture move and a capture sequence. It must demonstrate authoritative move validation, warning, player clearance, deterministic physical movement, collision safety, atomic state commitment and a meaningful tactical change.

This is a proposed prototype scope, not a claim that the mechanic has already been implemented or validated.

## Intended development direction

- Multiplayer-first tactical FPS.
- Windows PC as the initial target platform hypothesis.
- Unreal Engine 5 as the engine direction; exact production version/toolchain remains to be selected.
- Initial 6v6 prototype target, with larger player counts dependent on technical validation.
- Greybox proof before expensive final art or full production.

## What is not yet proven

The concept has not yet demonstrated technical feasibility, multiplayer reliability, player comprehension, repeat-play appeal, market demand, production economics or commercial performance. Those are explicit validation tasks, not implied achievements.
