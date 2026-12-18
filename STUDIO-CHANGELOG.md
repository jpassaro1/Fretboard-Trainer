# Fretboard Master — Studio edition preview
December 18, 2026

Based on the original GitHub main commit 3bb051216bfcb04ac402bbf393a2215d9dcb30e0. Main is not changed.

- New Studio, Explore, Practice, Tools and Progress screens route into the existing modes.
- Preserves every original static control ID and the existing local storage schema, including tabs, lesson completion and instrument-specific practice statistics.
- Fretboard map now uses a single selector; scale comparison, shape system and backing tracks are in an expandable drawer.
- Realistic generated studio and guitar collection artwork: compact Mini Martin, wine-red Les Paul Studio, mahogany Telecaster, sapele Martin Road Series grand auditorium, PRS T60E, black Hummingbird and Fiesta Red Jaguar. Approximations, not photos of the actual guitars.
- Retains the install manifest and updates the service-worker cache for the added artwork and CSS.
- Browser smoke tests: home, all original mode and map view entrances, note-answer scoring, progress update, scale comparison, CAGED, metronome start/stop.
- Hardware microphone, Safari/iPhone installation, Anthropic sheet music scan (requires user's key), and comprehensive edge-case regression testing remain to be validated. A separate preview origin has separate browser storage; original backup/restore can transfer supported progress.
