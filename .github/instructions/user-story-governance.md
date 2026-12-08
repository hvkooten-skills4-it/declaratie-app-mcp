---
description: Regels voor aanpassingen van user stories in dit project
applyTo: "**"
---

# User Story Governance

## Wijzigingsregel

User stories mogen **alleen worden gewijzigd als hun titel begint met [HvK]**.

Deze regel geldt altijd en voor iedereen:
- Voor alle agents, skills en tools
- Voor alle soorten wijzigingen (acceptatiecriteria, beschrijving, fields, etc.)
- Zonder uitzondering

## Voorbeelden

✅ **Mag worden gewijzigd:**
- `[HvK] Bijlagen toevoegen aan declaratie`
- `[HvK] Gebruiker kan zich aanmelden`

❌ **Mag niet worden gewijzigd:**
- `Bijlagen toevoegen aan declaratie`
- `[Other] Something else`
- Enig ander user story zonder [HvK]-prefix

## Implementatie

Voeg voor elke wijziging deze controle toe:

```python
if not title.startswith("[HvK]"):
    raise ValidationError(f"User story moet beginnen met [HvK]: {title}")
```

Dit voorkomt ongewilde wijzigingen in user stories buiten deze governance.
