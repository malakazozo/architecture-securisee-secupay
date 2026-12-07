# 🏦 Architecture de paiement sécurisée, résiliente et conforme (SecuPay)

Projet académique (cas fictif) — Module « Architecture sécurisée », Master 2 Cybersécurité & IA, EFREI.
Travail réalisé en équipe de trois. <!-- À COMPLÉTER : ta part précise (ateliers / missions que tu as portés) -->

## Contexte

SecuPay est une **FinTech de paiement électronique fictive** : plusieurs millions de transactions par jour, **99,99 % de disponibilité** visée, sous les contraintes **PCI DSS, RGPD et DORA** (et NIS2 pour ce que DORA ne couvre pas).

## Démarche en 3 ateliers

### Atelier 1 — Analyse de l'existant
Besoins métiers / techniques / sécurité, actifs critiques, cartographie des flux, matrice d'exigences, menaces prioritaires (**STRIDE**), trois hypothèses d'architecture → **architecture hybride retenue**.

### Atelier 2 — Architecture réseau et IAM
Architecture réseau **segmentée**, matrice de flux, politique **IAM** : rôles, **RBAC**, authentification forte, **PAM** pour les comptes privilégiés, protection des comptes techniques et des secrets, journalisation (logique **Zero Trust**).

### Atelier 3 — SOC, résilience et référentiels
- **PCA / PRA** : analyse d'impact, **RTO / RPO**, architecture de continuité multi-couches, gouvernance de crise, plan de test annuel (ex. RTO 15 min / RPO ≈ 0 sur le paiement).
- **SOC, SIEM, SOAR, NDR** : organisation du SOC, pipeline SIEM, comparaison des solutions, couverture **MITRE ATT&CK**, réponse à incident **PICERL**, budget annuel.
- **XDR/EDR, référentiel et risques** : Déclaration d'Applicabilité **ISO 27001** simplifiée, **5 risques EBIOS RM** prioritaires.

## Compétences mobilisées

`architecture sécurisée` `IAM` `RBAC` `PAM` `Zero Trust` `PCA/PRA` `RTO/RPO` `SOC` `SIEM` `EBIOS RM` `ISO 27001` `PCI DSS` `DORA` `RGPD` `STRIDE` `MITRE ATT&CK`

<!-- À AJOUTER : le schéma d'architecture réseau (image) dans /images -->
