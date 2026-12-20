# assistant-liv

**Liv – Unsere Künstlerin** ist eine Musik-Assistentin für AIbex AIBOS. In Version 0.1 hat sie ihre Identität: einen eigenen Prefix („👩🏼‍🎤 “), ein Logo für das AIBOS-Studio und eine Vorstellung als Komponistin. Komponieren kann sie in dieser Version noch nicht.

## Voraussetzung

AIBOS 0.8 oder neuer unter 1.0, in einem gebundenen Vault.

## Holen und zuordnen

```bash
aibos --fetch assistant-liv
```

Danach im Projekt zuordnen:

```
/aibos-assistant Liv
```

Das Paket bringt `skill-ticket` als Abhängigkeit mit: Wünsche an Liv setzt du mit `/ticket new` ab.

## Ausblick

Künftig soll Liv Audio-Dateien aus der Schublade `@Samples` lesen, daraus neue Stücke in einem ähnlichen Stil vorschlagen, das Arrangement als Noten sowie als MP3 bzw. MIDI ablegen und auf Wunsch mehrere Varianten auf einmal erarbeiten.

## Lizenz

Apache-2.0, siehe `LICENSE` und `NOTICE`.
