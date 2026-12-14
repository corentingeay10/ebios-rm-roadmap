# Feuille de route EBIOS RM

Guide pratique pour conduire une analyse de risques selon la méthode **EBIOS RM** (ANSSI), en déroulant ses **5 ateliers** dans l'ordre. Chaque atelier précise son objectif, ses données d'entrée, ses étapes et les tableaux à remplir.

> **Principe clé** : EBIOS RM est une démarche **par les risques** — on part des valeurs métier à protéger (Atelier 1), on identifie qui pourrait vouloir nuire et comment (Ateliers 2 et 3), on détaille les chemins d'attaque réalistes (Atelier 4), puis on décide du traitement de chaque risque (Atelier 5).

---

## Vue d'ensemble de la feuille de route

```
┌─────────────────────────────┐
│ ATELIER 1                   │  Cadrage et socle de sécurité
│  Quoi protéger ?            │  → valeurs métier, biens supports, événements redoutés
└──────────────┬──────────────┘
               ▼
┌─────────────────────────────┐
│ ATELIER 2                   │  Sources de risque
│  Qui peut nuire ?           │  → cartographie des sources de risque et tendances
└──────────────┬──────────────┘
               ▼
┌─────────────────────────────┐
│ ATELIER 3                   │  Scénarios stratégiques
│  Quelles stratégies ?       │  → scénarios stratégiques (source → événement redouté)
└──────────────┬──────────────┘
               ▼
┌─────────────────────────────┐
│ ATELIER 4                   │  Scénarios opérationnels
│  Quels chemins d'attaque ?  │  → chemins d'attaque détaillés, vraisemblance, risques
└──────────────┬──────────────┘
               ▼
┌─────────────────────────────┐
│ ATELIER 5                   │  Traitement du risque
│  Que fait-on ?               │  → stratégie, plan d'action, risques résiduels, synthèse
└─────────────────────────────┘
```

**Rôles impliqués** : comité de pilotage / direction, RSSI, responsables métiers, responsables SI, éventuellement prestataire EBIOS RM.

---

## Atelier 1 — Cadrage et socle de sécurité

### Objectif
Définir le périmètre de l'étude, identifier les **valeurs métier** (biens primaires) à protéger, les **biens supports** qui les réalisent, et les **événements redoutés** (atteintes) avec leur gravité. Faire l'inventaire du **socle de sécurité** existant.

### Données d'entrée
- Missions et activités de l'organisme, stratégie
- Description du système/ périmètre étudié (SI, processus, locaux, personnels)
- Politique de sécurité et référentiels applicables (ex. : PSSI, ISO 27001, RGPD, référentiels sectoriels ANSSI)

### Étapes
1. **Cadrage** : objectifs de l'étude, périmètre métier et périmètre technique, contraintes (délai, budget), hypothèses.
2. **Valeurs métier (biens primaires)** : lister missions, services, données et processus essentiels.
3. **Biens supports** : systèmes d'information, applications, infrastructures, réseaux, locaux, prestataires, personnels qui supportent les valeurs métier.
4. **Événements redoutés** : pour chaque valeur métier, définir les atteintes possibles en termes de **confidentialité (C), intégrité (I), disponibilité (D)**.
5. **Gravité** : coter chaque événement redouté sur l'échelle de gravité (voir Annexe A).
6. **Socle de sécurité** : inventorier les mesures de sécurité déjà en place et leur niveau de maturité.

### Livrables / tableaux à remplir

**1.1 Cadrage de l'étude**

| Champ | Description |
| --- | --- |
| Nom de l'étude | |
| Périmètre métier | |
| Périmètre technique (SI étudié) | |
| Objectifs de l'étude | |
| Contraintes et hypothèses | |
| Parties prenantes | |

**1.2 Valeurs métier (biens primaires)**

| ID | Valeur métier (mission / donnée / service) | Description | Propriétaire | Besoins C-I-D |
| --- | --- | --- | --- | --- |
| VM-01 | | | | C / I / D |
| VM-02 | | | | |

**1.3 Biens supports**

| ID | Bien support | Type (applicatif, infrastructure, humain, local, prestataire) | Supporte (ID VM) | Responsable |
| --- | --- | --- | --- | --- |
| BS-01 | | | | |

**1.4 Événements redoutés et gravité**

| ID | Événement redouté | Valeur métier visée (ID VM) | Atteinte (C/I/D) | Description de l'impact | Gravité (1-4) |
| --- | --- | --- | --- | --- | --- |
| ER-01 | Ex. : fuite de données clients | VM-01 | C | | |

**1.5 Socle de sécurité existant**

| ID | Mesure de sécurité | Domaine | Biens couverts | Niveau de maturité (faible/moyen/fort) | Référentiel associé |
| --- | --- | --- | --- | --- | --- |
| MS-01 | | | | | |

---

## Atelier 2 — Sources de risque

### Objectif
Identifier et caractériser les **sources de risque** (acteurs ou phénomènes) susceptibles de porter atteinte aux valeurs métier, ainsi que les **tendances** qui font évoluer la menace.

### Données d'entrée
- Résultats de l'Atelier 1 (valeurs métier, biens supports)
- Threat intelligence, rapports sectoriels (CERT, ANSSI), retours d'expérience

### Étapes
1. **Lister les sources de risque** par catégorie : cybercriminels (rançongiciels), États / espionnage, hacktivistes, concurrents, employés ou prestataires malveillants, erreurs humaines, phénomènes naturels/accidentels.
2. **Caractériser chaque source** : cible privilégiée, motivation, niveau de ressources et de capacité (faible / moyen / élevé / expert).
3. **Identifier les tendances** : rançongiciels, attaques de la chaîne logistique (supply chain), cloud, IA offensive, hameçonnage ciblé (spear-phishing), etc.

### Livrables / tableaux à remplir

**2.1 Cartographie des sources de risque**

| ID | Source de risque | Catégorie | Cible privilégiée (ID VM / BS) | Motivation | Niveau de capacité | Activité constatée |
| --- | --- | --- | --- | --- | --- | --- |
| SR-01 | | | | | | |

**2.2 Tendances de la menace**

| Tendance | Pertinence pour le périmètre | Source d'information | Impact attendu |
| --- | --- | --- | --- |
| Ex. : rançongiciels ciblant le secteur | | CERT-FR, ANSSI | |

---

## Atelier 3 — Scénarios stratégiques

### Objectif
Construire les **scénarios stratégiques** : pour chaque source de risque pertinente, décrire **qui attaque quoi, pourquoi et par quel chemin de haut niveau** pour atteindre un événement redouté.

### Données d'entrée
- Événements redoutés et gravité (Atelier 1)
- Sources de risque (Atelier 2)
- Socle de sécurité (Atelier 1)

### Étapes
1. Sélectionner les couples (source de risque × événement redouté) les plus pertinents.
2. Pour chaque couple, décrire le **scénario stratégique** : objectif de l'attaquant, chemin stratégique (ex. : « compromettre un prestataire pour atteindre le SI interne »).
3. Évaluer la **vraisemblance stratégique** (échelle, voir Annexe A) en tenant compte de la motivation, des moyens et des mesures existantes.
4. Identifier les **parties prenantes** impliquées (internes et externes).

### Livrables / tableaux à remplir

**3.1 Scénarios stratégiques**

| ID | Scénario stratégique | Source de risque (ID SR) | Événement redouté visé (ID ER) | Chemin de haut niveau | Vraisemblance stratégique (1-4) | Parties prenantes impliquées |
| --- | --- | --- | --- | --- | --- | --- |
| SS-01 | | | | | | |

---

## Atelier 4 — Scénarios opérationnels

### Objectif
Détailler les scénarios stratégiques en **scénarios opérationnels** : les chemins d'attaque concrets, technique par technique, et évaluer chaque **risque** (gravité × vraisemblance opérationnelle).

### Données d'entrée
- Scénarios stratégiques retenus (Atelier 3)
- Connaissance technique du SI (architecture, biens supports, mesures de sécurité)

### Étapes
1. **Détailler les chemins d'attaque** : décomposer chaque scénario stratégique en étapes opérationnelles (reconnaissance, compromission initiale, escalade de privilèges, mouvement latéral, exfiltration / destruction / chiffrement...). S'appuyer sur un référentiel de techniques (ex. : MITRE ATT&CK).
2. **Évaluer la vraisemblance opérationnelle** de chaque chemin (échelle, Annexe A), en tenant compte des mesures de sécurité existantes.
3. **Évaluer la gravité** des impacts (héritée de l'événement redouté).
4. **Coter les risques** : Risque = Gravité × Vraisemblance, et les reporter dans la **matrice des risques**.

### Livrables / tableaux à remplir

**4.1 Scénarios opérationnels (chemins d'attaque)**

| ID | Scénario opérationnel | Scénario stratégique (ID SS) | Étapes du chemin d'attaque (techniques) | Biens supports visés (ID BS) | Mesures existantes contournées | Vraisemblance opérationnelle (1-4) |
| --- | --- | --- | --- | --- | --- | --- |
| SO-01 | | | | | | |

**4.2 Matrice des risques**

| ID | Risque | Scénario opérationnel (ID SO) | Événement redouté (ID ER) | Gravité (1-4) | Vraisemblance (1-4) | Niveau de risque (G × V) | Priorité |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R-01 | | | | | | | |

**4.3 Matrice gravité × vraisemblance**

| | Vraisemblance 1 | Vraisemblance 2 | Vraisemblance 3 | Vraisemblance 4 |
| --- | --- | --- | --- | --- |
| **Gravité 4** | | | | |
| **Gravité 3** | | | | |
| **Gravité 2** | | | | |
| **Gravité 1** | | | | |

*(Reporter chaque risque R-xx dans la case correspondante.)*

---

## Atelier 5 — Traitement du risque

### Objectif
Décider, pour chaque risque, de la **stratégie de traitement**, construire le **plan d'action** (mesures de sécurité, responsables, échéances, coûts), évaluer les **risques résiduels**, puis produire la **synthèse** validée par le comité de pilotage.

### Données d'entrée
- Matrice des risques (Atelier 4)
- Socle de sécurité existant (Atelier 1)
- Budget et contraintes de l'organisme

### Étapes
1. **Choisir une stratégie par risque** :
   - **Réduction** : ajouter/renforcer des mesures de sécurité ;
   - **Transfert** : assurance, contrat avec pénalités ;
   - **Évitement** : supprimer l'activité ou la valeur exposée ;
   - **Acceptation** : risque accepté tel quel (documenté et validé).
2. **Construire le plan d'action** : pour chaque mesure, définir le responsable, l'échéance, le coût estimé et l'indicateur de suivi.
3. **Évaluer les risques résiduels** après traitement (nouvelle gravité / vraisemblance).
4. **Rédiger la synthèse** et la faire valider (RSSI, direction, comité de pilotage).

### Livrables / tableaux à remplir

**5.1 Stratégie de traitement**

| Risque (ID R) | Stratégie (réduction / transfert / évitement / acceptation) | Justification | Décideur |
| --- | --- | --- | --- |
| R-01 | | | |

**5.2 Plan d'action**

| ID | Mesure de sécurité | Risque traité (ID R) | Responsable | Échéance | Coût estimé | Indicateur de suivi | Statut |
| --- | --- | --- | --- | --- | --- | --- | --- |
| PA-01 | | | | | | | |

**5.3 Risques résiduels**

| Risque (ID R) | Gravité résiduelle | Vraisemblance résiduelle | Niveau résiduel | Accepté par | Date de revue |
| --- | --- | --- | --- | --- | --- |
| R-01 | | | | | |

**5.4 Synthèse de l'étude (à valider)**

| Champ | Contenu |
| --- | --- |
| Périmètre étudié | |
| Nombre de valeurs métier / événements redoutés | |
| Nombre de risques identifiés et leur répartition (matrice) | |
| Stratégies de traitement retenues | |
| Plan d'action (nombre de mesures, budget global, échéances) | |
| Risques résiduels acceptés | |
| Prochaines revues (date de réexamen périodique) | |
| Validation (RSSI / comité de pilotage, date) | |

---

## Annexes

### Annexe A — Échelles de cotation (à adapter)

**Gravité** :

| Niveau | Signification |
| --- | --- |
| 1 — Négligeable | Impact mineur, sans conséquence métier significative |
| 2 — Significative | Impact maîtrisable, conséquences limitées |
| 3 — Grave | Impact majeur sur une activité, coûts ou image significatifs |
| 4 — Critique | Arrêt d'activité, pertes financières majeures, danger pour des personnes, sanction réglementaire |

**Vraisemblance** :

| Niveau | Signification |
| --- | --- |
| 1 — Improbable | Nécessite des moyens exceptionnels |
| 2 — Peu vraisemblable | Possible mais demande des moyens importants |
| 3 — Vraisemblable | Scénario réaliste avec les moyens usuels de la menace |
| 4 — Très vraisemblable | Scénario facile à mettre en œuvre, déjà observé dans le secteur |

### Annexe B — Glossaire

- **Bien primaire (valeur métier)** : ce que l'organisme cherche à protéger (données, missions, services).
- **Bien support** : ce qui réalise/contribue à la valeur métier (SI, personnes, locaux, prestataires).
- **Événement redouté** : atteinte portée à une valeur métier (en C, I ou D).
- **Source de risque** : acteur ou phénomène à l'origine d'un risque.
- **Scénario stratégique / opérationnel** : description de haut niveau / détaillée d'une attaque.
- **Risque** : combinaison d'un événement redouté et d'un scénario (gravité × vraisemblance).
- **Risque résiduel** : risque restant après application des mesures de traitement.

### Annexe C — Références

- Guide EBIOS RM de l'ANSSI : https://www.ssi.gouv.fr/guide/ebios-risk-manager/
- MITRE ATT&CK : https://attack.mitre.org/
- Référentiels ANSSI (PSSI, guides sectoriels) : https://www.ssi.gouv.fr/
