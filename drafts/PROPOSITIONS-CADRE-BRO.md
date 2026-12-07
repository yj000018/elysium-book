# Propositions de cadre — ELYSIUM (par Bro)

**Statut :** `PROPOSAL / NON_CANONICAL`. Rien ici ne modifie un fichier existant ; tout est **à valider par Yannick**.
**Date :** 2026-10-26 · **Origine :** test P05 ([drafts/P05-draft-BRO.md](P05-draft-BRO.md), verdict « presque »).

Les trois manques identifiés : (A) brief P05, (B) format canonique de chapitre + levée de « No premature prose », (C) thèse du fondateur par chapitre. Plus (D) statut d'ETF-S-003.

---

## A) P05 — Brief diagnostique d'Agency (modèle P04)

**Document ID :** `P05-AGENCY-DIAGNOSTIC-BRIEF-001` (proposé) · **Spine :** `SP-05` · **Statut proposé :** `DIAGNOSTIC_BRIEF_PROPOSED / PROSE_TEST_ONLY`
**Autorité :** P02 v0.3 `ACCEPTED_AS_CONTROLLED_WORKING_DRAFT` · **Continuité :** P03, P04 v0.1 `DRAFT / EDITORIAL_REVIEW`

### 1. Fonction
Développer la troisième fondation de Taxonomy A : **Agency** — création de valeur, travail, innovation et échange, comme mobilisation du potentiel humain.

P05 doit : (1) définir Agency comme champ de mobilisation et de coordination de l'action productive ; (2) situer ses six facettes sans les autonomiser ; (3) appliquer les deux couches de douze étapes de P02 ; (4) expliciter les couplages avec les six autres fondations ; (5) préserver ETF sans fusion A/B ; (6) garder B.Knowledge autonome ; (7) distinguer faits sourcés, dérivés, cadre ELYSIUM, hypothèses de transition et claims en revue.

P05 ne doit pas encore : présenter une « économie régénérative » comme acquise ; réduire Agency à l'économie de marché ou au PIB ; absorber l'innovation dans B.Knowledge ; transformer finance régénérative ou revenu de base en prescription ; fermer les claims sur IA et emploi ; promouvoir quoi que ce soit en `CANONICAL`.

### 2. Définition de référence A.F03
> The mechanisms of value creation, work, innovation, and economic exchange.

Fonction : mobilise le potentiel humain et coordonne l'action productive. Pathologie : financiarisation, aliénation du travail, économie extractive. Direction : entreprise à mission, finance régénérative, production distribuée. Repères de Taxonomy A, pas une théorie économique validée.

### 3. Facettes A.F03
| ID | Facette | Cadrage P05 |
|---|---|---|
| `F03_01` | Economy | Allocation, échange, mesure de la valeur (au-delà du PIB) |
| `F03_02` | Work | Travail rémunéré et non rémunéré, sens, care, automatisation |
| `F03_03` | Finance | Crédit, capital, monnaie, financiarisation — sans prescription |
| `F03_04` | Entrepreneurship | Initiative, prise de risque, formes d'entreprise |
| `F03_05` | Innovation | Création de nouveauté technique et organisationnelle ; frontière avec B.Knowledge |
| `F03_06` | Production | Fabrication, chaînes de valeur, production distribuée, liens matière/énergie |

Matrices F03_01–F03_06 : `RECOVERED_DRAFT_QA_PENDING`, usage comme exemples qualifiés seulement.

### 4. Relation avec Taxonomy B
```text
ETF-0007   A.F03 Agency ↔ B.F03 (Economy)   PRIMARY_CORRESPONDENCE
ETF-S-003  A.F03 ↔ B.F01 Knowledge          SECONDARY_CORRESPONDENCE  status = deferred
```
Pas de synonymie. Réserve : A loge Innovation dans Agency ; B dédie une fondation à Knowledge. Comparaison à portée explicite, pas de normalisation silencieuse (voir D).

### 5. Douze étapes
Couche A (Definition → Metrics / Signals of Health) et couche E (exemples, crises, projets, risques) séparées selon `12-STEP-LAYER-CROSSWALK-001`. Une absence dans E ≠ absence dans A.

### 6. Couplages
- **Material Base** : énergie, ressources, infrastructures, empreinte de la production ;
- **Vitality** : économie du soin, agriculture, coûts sanitaires du travail ;
- **Cohesion** : inégalités, sens du travail, appartenance professionnelle ;
- **Governance** : droit de la propriété, régulation financière, fiscalité, communs ;
- **Vision** : science, R&D, IA, données, éducation ;
- **Consciousness** : motivation, valeur, « pour quoi agit-on », dignité.

### 7. Réserves probatoires
Claims financiarisation (parts du PIB, dette globale) ; IA et destruction/création d'emplois ; productivité vs salaires ; efficacité de la finance « verte/régénérative » ; revenu universel ; économie du don / post-croissance comme résultats démontrés ; métriques ELYSIUM non validées. Les claims `REVIEW` restent qualifiés.

### 8. Structure proposée (8 sections, cf. B)
P05.1 L'action comme condition de civilisation · P05.2 Les six facettes · P05.3 Pathologies (financiarisation, aliénation, extraction) · P05.4 Boucles et dépendances · P05.5 A.Agency et B (ETF-0007, ETF-S-003) · P05.6 Leviers · P05.7 Régénération et transition · P05.8 Passage vers les matrices / pont vers Cohesion.

### 9. Corpus autorisé
`ontology-map.md` ; `EDITORIAL-SPINE-001.md` ; `RELATION-REGISTRY.yaml` (ETF-0007, ETF-S-003) ; `CANONICAL_FACET_ID_MAP` ; matrices F03 comme exemples qualifiés ; sources à acquérir (OCDE, BRI, OIT, FMI) pour chiffres. Pas d'import silencieux.

### 10. Critères de sortie
A.F03 et six facettes bornées ; ETF-0007 / ETF-S-003 distingués ; B.Knowledge autonome ; couches A/E visibles ; réserves écrites ; thèse du fondateur validée (C) ; **Yannick autorise séparément la prose**.

### 11. Interdictions
Ne pas modifier `P05_FOUNDATION_03_AGENCY.md`, `ontology-map.md`, taxonomies, matrices ; ne pas fermer ETF différées ; pas de `CANONICAL`.

---

## B) Format canonique de chapitre

**Recommandation : 8 sections, 2 000–3 000 mots par chapitre de fondation (v1), les 12 étapes restant une grille d'analyse, pas des titres.**

Pourquoi : (1) P03 et P04 existent déjà ainsi — c'est le format réel, il marche ; (2) les 12 étapes sont couvertes *à l'intérieur* des 8 sections (crosswalk), sans répétition mécanique ; (3) 2–3k mots = ton approche « cadre d'abord, puis l'IA déroule » : rapide à générer, réviser, traduire ; (4) l'approfondissement (4–15k) se fera en Phase 3 par facettes, pas en gonflant les chapitres.

### Édits proposés (non appliqués)

**`07-prompts/chapter-writing-template.md`** — ajouter en tête :
```md
> **Format canonique v1 (foundation chapters P03–P09):** 8 sections, 2,000–3,000 words.
> Sections: 1 Condition · 2 Facets · 3 Pathologies · 4 Loops & dependencies ·
> 5 A/B federation (ETF) · 6 Leverage points · 7 Regeneration & transition · 8 Bridge.
> The 12 steps below are an analysis checklist mapped via 12-STEP-LAYER-CROSSWALK-001,
> not mandatory headings. Each chapter requires a validated diagnostic brief and founder thesis.
```
et remplacer les fourchettes : `foundation chapter (v1): 2,000–3,000 words · facet expansion (Phase 3): 4,000–7,000 words`.

**`00-meta/production-roadmap.md`** — Phase 1 :
```md
## Phase 1 — Ontology Stabilization
- [x] Confirm 3 scales (P02 v0.3 accepted 2026-10-14)
- [x] Confirm 7 foundations (P02 v0.3)
- [x] Confirm 38 facets — working list; labels under review, non-blocking
- [x] Confirm 12-step matrix (12-STEP-LAYER-CROSSWALK-001)
```

**`00-meta/EDITORIAL-SPINE-001.md`** — règle « No premature prose », remplacer par :
```md
| Gated prose | Foundation prose (P05–P09) may start once its diagnostic brief and founder thesis are validated by Yannick. Drafts stay `non_canonical` until editorial review. |
```

---

## C) Thèses du fondateur (proposées — à valider par Yannick)

Ancrage : ta quête de la nature de la réalité (science + réalisation intérieure), la non-dualité (Spira, Advaita), la transformation civilisationnelle (Rifkin, Scharmer), et ton désir de transmettre, d'être un phare pour le nouveau monde.

**P05 — Agency** · *à valider par Yannick*
> Our economy is the most powerful expression of human agency ever built, yet it has forgotten what it is for. Value has been abstracted into finance, work separated from meaning, and innovation harnessed to extraction rather than flourishing. Agency is not a problem to be suppressed but a potential to be redirected: from accumulation to contribution, from scarcity to creativity. When people act from a sense of wholeness rather than lack, enterprise, technology and money become tools of regeneration. The transition of the economy is, at root, a transition in why we act.

*FR :* L'économie est la plus grande expression de la capacité d'agir humaine, mais elle a oublié sa finalité. Il ne s'agit pas de freiner l'action mais de la réorienter, de l'accumulation vers la contribution. Quand on agit depuis la plénitude plutôt que le manque, l'argent et la technologie deviennent régénérateurs.

**P06 — Cohesion** · *à valider par Yannick*
> Separation is the root illusion of our age, and fragmentation is its social form. Atomized individuals, polarized groups and lost narratives are symptoms of a civilization that no longer feels its own interconnection. Cohesion cannot be imposed by rules or markets; it grows from shared meaning, art and genuine relationship. A regenerative society rediscovers belonging as the lived recognition that we are not separate.

*FR :* La séparation est l'illusion racine de l'époque ; la fragmentation sociale en est la forme. La cohésion naît du sens partagé et de la relation vraie, quand on reconnaît qu'on n'est pas séparés.

**P07 — Governance** · *à valider par Yannick*
> Our institutions were designed for a slower, smaller, more separate world. They now manage planetary interdependence with tools built for competition between parts. Good governance is not control from above but the capacity of a whole to sense, decide and correct itself. The next civilization will need institutions that are transparent, participatory and anchored in the long term, and leaders who serve the whole rather than a part.

*FR :* Nos institutions gèrent l'interdépendance planétaire avec des outils faits pour la compétition. Gouverner, c'est permettre à un tout de se percevoir, décider et se corriger ; il faut des leaders au service du tout.

**P08 — Vision** · *à valider par Yannick*
> Science has given us extraordinary power over matter while leaving the nature of reality, and of the knower, largely unexamined. Knowledge has fragmented into specialties that rarely meet, and education trains functions rather than awakens minds. A civilization's vision is only as deep as its understanding of what is real. The coming synthesis will unite rigorous inquiry with direct inner investigation, so that knowing becomes wisdom.

*FR :* La science a donné un pouvoir immense sur la matière sans interroger la nature du réel ni de celui qui connaît. La vision de demain unira la rigueur scientifique et l'investigation intérieure directe : le savoir devient sagesse.

**P09 — Consciousness** · *à valider par Yannick*
> Every crisis described in this book is, at its deepest level, a crisis of consciousness: the belief that we are separate selves in a world of objects. This is not merely a philosophical error; it shapes how we produce, govern, relate and consume. When awareness recognizes itself as the common ground of all experience, care for the whole becomes natural rather than imposed. Civilizational transformation begins, and is sustained, in this shift of identity — and it is available to every human being, now.

*FR :* Toutes les crises du livre sont au fond une crise de conscience : croire qu'on est un moi séparé dans un monde d'objets. Quand la conscience se reconnaît comme le fond commun de toute expérience, prendre soin du tout devient naturel. La transformation commence là, et elle est accessible à chacun, maintenant.

---

## D) Statut proposé pour ETF-S-003

**Proposition :** garder `status = deferred`, ajouter une **scope note** et une condition de clôture :
```yaml
ETF-S-003:
  relation: A.F03 Agency ↔ B.F01 Knowledge
  relation_type: SECONDARY_CORRESPONDENCE
  status: deferred
  scope_note: "Overlap limited to F03_05 Innovation (R&D, applied knowledge). A.Vision holds science/education; B.Knowledge is autonomous."
  closure_condition: "Review together with P08 Vision brief (A.F06 ↔ B.F01)."
```
Raison : la vraie correspondance de B.Knowledge passe surtout par Vision ; la trancher dans P05 serait prématuré. *À valider par Yannick.*
