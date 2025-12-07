# Rapport d'Étude de Faisabilité Juridique
## Seafarer Cloud

---

**Version :** 1.0

**Date :** 7 décembre 2025

**Confidentialité :** Document interne

**Statut :** **Projet Juridiquement Faisable**

---

## Article 1. Description du Projet

**Seafarer Cloud** est une plateforme SaaS d'automatisation et d'optimisation d'infrastructures multi-cloud intelligente, destinée aux professionnels. La plateforme intègre deux modules d'Intelligence Artificielle distincts :

- **Module 1 (Audit & Cadrage) :** Analyse des besoins techniques via DeepSeek (LLM) et génération de cahiers des charges + devis multi-cloud.
- **Module 2 (Déploiement Automatisé) :** Génération de scripts Infrastructure-as-Code (Terraform) via Gemini 3 Pro et déploiement orchestré sur AWS, Azure, GCP, OVH.

Le service est fourni via une plateforme cloud hébergée en Union Européenne, avec support 24/7 et SLA de disponibilité 99,9 %.

---

## Article 2. Aspects Juridiques Délicats et Analyse des Risques

### Tableau Synthétique : Aspects Juridiques, Risques et Parades

| **N°** | **Aspect Juridique Délicat** | **Thème Réglementaire Impacté** | **Alerte Critique** | **Parade Mise en Œuvre** | **Coût Estimé (EUR)** | **Délai** |
|---|---|---|---|---|---|---|
| **1** | **Intelligence Artificielle (IA)** | Règlement AI Act (UE 2024/1689) | Modules IA classifiés comme Risque Limité (Audit) et Risque Élevé (Déploiement). Absence de supervision humaine = Violation Art. 14 (Human-in-the-Loop). | Intégration d'un mécanisme de validation humaine bloquant obligatoire avant terraform apply. Droit de contestation dans les 5 jours. Documentation ADIN (Loi ADIN). | 15 000 € (Audit de conformité + Documentation) | 6 mois |
| **2** | **Protection des Données Personnelles** | RGPD (UE 2016/679) | Traitement de DP (identifiants utilisateurs, logs, données IAM). Risque de non-notification d'incident (Art. 34). Risque de violation Art. 22 (décisions automatisées). | DPA signés avec Clients et Cloud Providers (AWS/Azure/GCP). Registre des Traitements maintenu. Procédure de notification incident 72h. DPIA-IA réalisée. DPO désigné. | 8 000 € (DPO + Audit RGPD annuel) | 3 mois |
| **3** | **Transferts Internationaux** | RGPD + Arrêt Schrems II (C-311/18) | Transfert de données hors UE (US Cloud Act). Absence de garanties contractuelles = Invalidité du transfert. | **Par défaut :** Stockage en UE (France, Allemagne, Belgique). **En cas de transfert hors UE :** SCC signées + Chiffrement renforcé (AES-256) + Consentement explicite du Client. Documentation Schrems II. | 5 000 € (Audit initial) + 2 000 €/an (Maintenance) | 2 mois (initial) |
| **4** | **Cybersécurité et Gestion des Incidents** | Directive NIS 2 (UE 2022/2555) | Seafarer classée comme CSPS (Cloud Service Provider). Obligation de notification incident 24h (Alerte Précoce). Absence de mesures de sécurité de base = Amende ANSSI. | Documentation NIS 2 complète. Audit trimestriel des risques cyber. Chiffrement AES-256 (repos/transit). MFA obligatoire. Procédure de notification 24h/72h à l'ANSSI. Certification ISO 27001. | 12 000 € (Certification ISO 27001 initiale) + 5 000 €/an (Audit) | 12 mois (Certification) |
| **5** | **Propriété Intellectuelle (PI)** | Code du CPI (France) + Directives UE PI | Propriété du code généré par l'IA incertaine. Violation des droits d'auteur des composants open source (GPL, AGPL). | Attribution claire : Code Terraform = Propriété Client. System Prompts IA = Propriété Seafarer. Audit des licences open source mensuels. Clauses de cession de droits dans les contrats prestataires. Dépôt APP du code source. | 3 000 € (Audit initial + Dépôt APP) + 1 000 €/an (Maintenance) | 1 mois |
| **6** | **Responsabilité Civile et Limitation** | Code Civil (Art. 1240-1246) + CGV | Risque de responsabilité illimitée en cas de dommage (déploiement infrastructure défaillante). | Clause de limitation de responsabilité dans les CGV (plafonnée au montant payé sur 12 mois). Assurance responsabilité civile professionnelle (E&O). SLA avec crédits de service (non remboursable). | 4 000 €/an (Assurance E&O : 2M€ couverture) | En continu |
| **7** | **Conformité Commerciale** | Code du Commerce + LCEN (Loi Confiance Numérique) | Absence de mention légales, CGV/CGU non conformes = Pénalités DGCCRF. Absence de droit de rétractation = Violation de la loi. | CGV/CGU/CGS conformes à la LCEN. Mentions légales visibles sur le site. Mentions claires sur l'IA (Art. 50 AI Act). Droit de rétractation pour abonnements (sauf si début d'exécution). Droit de contestation IA (5 jours). | 2 000 € (Audit légal) + 500 €/an (Mise à jour annuelle) | 1 mois |
| **8** | **Résolution des Différends** | Directive ADR (UE 2013/11) + Droit Français | Absence de dispositif de médiation = Obligation légale manquante. Litiges clients = Coûts judiciaires élevés. | Médiation obligatoire avant action en justice (Clause SLA). Clause d'arbitrage optionnelle pour litiges > 100 k€. Tribunal compétent : Strasbourg (France). | 1 500 € (Mise en place procédure de médiation) | 1 mois |
| **9** | **Durée de Conservation des Données** | RGPD Art. 5 (Limitation de la Durée) | Rétention excessive des données = Violation RGPD. | Politique de suppression des données : 12 mois après fin du contrat. Sauvegardes conservées 1 an pour audit légal. Client peut demander suppression immédiate. | Inclus dans processus interne | En continu |
| **10** | **Accessibilité et Discrimination** | Loi AGEC (France) + Directive Accessibilité (UE 2019/882) | Site/Plateforme non accessible aux personnes en situation de handicap = Discrimination. | Audit d'accessibilité WCAG 2.1 (AA minimum). Plan de conformité sur 3 ans. Formation équipe UX/Dev. | 6 000 € (Audit initial) + 2 000 €/an (Amélioration continue) | 3 mois |

---

## Article 3. Budget Global de Conformité

| **Domaine de Conformité** | **Coûts Initiaux (Année 1)** | **Coûts Annuels (Année 2+)** |
|---|---|---|
| **AI Act (ADIN + Documentation)** | 15 000 € | 2 000 € |
| **RGPD (DPO + Audit)** | 8 000 € | 8 000 € |
| **Schrems II (Audit transferts)** | 5 000 € | 2 000 € |
| **NIS 2 (ISO 27001)** | 12 000 € | 5 000 € |
| **Propriété Intellectuelle** | 3 000 € | 1 000 € |
| **Responsabilité Civile (Assurance)** | 4 000 € | 4 000 € |
| **Conformité Commerciale (CGV/CGU/LCEN)** | 2 000 € | 500 € |
| **Résolution des Différends (Médiation)** | 1 500 € | 500 € |
| **Accessibilité (WCAG 2.1)** | 6 000 € | 2 000 € |
| **Divers (Formation, Outils, Consulting)** | 5 000 € | 2 000 € |
| **TOTAL** | **61 500 €** | **26 500 €** |

---

**Document confidentiel réservé à la Direction et aux Responsables Conformité.**
