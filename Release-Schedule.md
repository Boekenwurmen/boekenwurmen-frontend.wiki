# Release Schedule - Boekenwurmen Frontend

## Overzicht
Dit document beschrijft de release planning voor de lange termijn van het Boekenwurmen project.  De planning is gecoördineerd met zowel eindgebruikers ( school en leerkrachten) als het ontwikkelteam.

---

## Release Cadans
We volgen een **sprint-gebaseerde release cyclus**: 
- **Sprint duur**: 2-3 weken
- **Minor releases (0.x)**: Aan het einde van elke sprint
- **Major releases (x.0)**: Na elke 3-4 sprints of bij significante mijlpalen

---

## Release Planning 2025-2026

| Versie | Geplande Datum | Type | Belangrijkste Features | Status |
|--------|---------------|------|------------------------|--------|
| v0.1 | 30 nov 2025 | Minor | Basis setup, design | ✅ Released |
| v0.2 | 15 dec 2025 | Minor | Login, accounts, library, tutorial | ✅ Released |
| v0.3 | (onderdeel v1.0) | Minor | Mobile support, woorduitleg, admin page | ✅ Released |
| **v1.0** | 12 jan 2026 | **Major** | Eerste productie-release, alle kernfunctionaliteit | ✅ Released |
| v1.1 |  24 jan 2026 | Minor | Bugfixes, performance verbeteringen | ✅ Released |
| v1.2 | 15 jan 2026 | Minor | Nieuwe verhalen, UI verbeteringen | ✅ Released |
| **v2.0** | jan 2026 | **Major** | Nieuwe grote features (TBD) | 📋 Gepland |

---

## Coördinatie met Stakeholders

### Eindgebruikers (Basisschool/Leerkrachten)
- **Feedback momenten**: Na elke major release (v1.0, v2.0, etc.)
- **Demo sessies**: 1x per maand of na significante updates
- **Communicatiekanaal**: [Discord / E-mail / Meetings]

### Ontwikkelteam
- **Sprint planning**: Start van elke sprint
- **Sprint review**: Einde van elke sprint (release kandidaat)
- **Retrospective**: Na elke release

---

## Release Process

### 1. Voorbereiding (1-2 dagen voor release)
- [ ] Alle features gemerged naar `develop`
- [ ] Code review voltooid
- [ ] Alle tests slagen (CI pipeline groen)
- [ ] Release notes geschreven

### 2. Release (release dag)
- [ ] Merge `develop` → `main`
- [ ] Tag aanmaken (vX.X)
- [ ] GitHub Release publiceren
- [ ] Deployment naar productie

### 3. Post-release
- [ ] Stakeholders informeren
- [ ] Monitoring van productie
- [ ] Feedback verzamelen

---

## Versioning Strategie
We gebruiken **Semantic Versioning (SemVer)**:
- `MAJOR.MINOR. PATCH`
- **MAJOR**: Breaking changes of grote nieuwe functionaliteit
- **MINOR**: Nieuwe features, backward compatible
- **PATCH**:  Bugfixes

---

## Contact
Voor vragen over de release planning, neem contact op met:
- **Product Owner**: [Gijs-Achraf-Damian-Boaz-Saeed]
- **Scrum Master**: [Achraf]
- **Tech Lead**: [Boaz]

---

*Laatst bijgewerkt: 19 januari 2026*