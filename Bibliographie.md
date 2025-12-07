# Bibliographie
## Seafarer Cloud

---

**Version :** 1.0

**Date :** 7 décembre 2025

**Confidentialité :** Document interne

---

## Article 1. Sources Officielles Primaires (Textes de Loi)

### 1.1. Réglementations Européennes

| **Source Officielle** | **Référence** | **URL Officiel** | **Application Seafarer** |
|---|---|---|---|
| **Règlement Général sur la Protection des Données** | Règlement (UE) 2016/679 du 27 avril 2016 | https://eur-lex.europa.eu/eli/reg/2016/679/oj | Base légale pour RGPD.md, DPA(Client).md, DPIA-IA.md, Registre de traitement.md |
| **Règlement sur l'Intelligence Artificielle** | Règlement (UE) 2024/1689 du 13 septembre 2024 | https://eur-lex.europa.eu/eli/reg/2024/1689/oj | Base légale pour IA act.md, ADIN.md, DPIA-IA.md, CGS.md (Human-in-the-Loop Art. 14) |
| **Directive NIS 2** | Directive (UE) 2022/2555 du 14 décembre 2022 | https://eur-lex.europa.eu/eli/dir/2022/2555/oj | Base légale pour NIS2.md, ISO27001.md, CGS.md (notification 24h/72h), SLA.md |
| **Directive Accessibilité Numérique** | Directive (UE) 2019/882 du 17 avril 2019 | https://eur-lex.europa.eu/eli/dir/2019/882/oj | Base légale pour exigences WCAG 2.1 Level AA |
| **Directive ADR** | Directive (UE) 2013/11 du 21 mai 2013 | https://eur-lex.europa.eu/eli/dir/2013/11/oj | Base légale pour CGV.md (Art. 7 - Médiation obligatoire) |

### 1.2. Législation Française

| **Source Officielle** | **Référence** | **URL Officiel** | **Application Seafarer** |
|---|---|---|---|
| **Loi pour la Confiance dans l'Économie Numérique (LCEN)** | Loi n°2004-575 du 21 juin 2004 | https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000000801164 | Base légale pour CGU.md (Art. 2 - Mentions légales), CGV.md (Art. 4 - Droit rétractation) |
| **Loi ADIN** | Loi n°2024-1441 du 30 décembre 2024 | https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000050659803 | Base légale pour ADIN.md (obligation déclaration CNIL) |
| **Code du Travail - Attribution PI** | Article L611-7 (modifié) | https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000006901160 | Base légale pour PI.md (Art. 2.2.1 - Propriété créations salariés) |
| **Code de la Propriété Intellectuelle** | Parties Livre I-VII | https://www.legifrance.gouv.fr/codes/cpi | Base légale pour PI.md (droits d'auteur, brevets, marques, secrets commerciaux) |
| **Code Civil - Responsabilité** | Articles 1240-1246 | https://www.legifrance.gouv.fr/codes/cpi/article_cc_1240 | Base légale pour CGV.md (Art. 4 - Limitation responsabilité) |

---

## Article 2. Normes et Standards Internationaux Fiables

| **Standard International** | **Organisme** | **Référence** | **URL** | **Application Seafarer** |
|---|---|---|---|---|
| **ISO/IEC 27001:2022** | International Organization for Standardization | Norme ISO 27001:2022 | https://www.iso.org/standard/27001 | Base technique pour ISO27001.md (gouvernance SMSI, audit, rôles) |
| **WCAG 2.1** | W3C (Web Accessibility Initiative) | Web Content Accessibility Guidelines 2.1 | https://www.w3.org/WAI/WCAG21/quickref/ | Base technique pour accessibilité minimale (Level AA) |

---

## Article 3. Guidance Officiels et Recommandations Fiables

### 3.1. France

| **Autorité** | **Document Officiel** | **URL** | **Application Seafarer** |
|---|---|---|---|
| **CNIL** (Autorité de régulation données) | Guide de conformité RGPD pour SaaS | https://www.cnil.fr/fr/guides | Guide pour RGPD.md, DPA(Client).md, DPIA-IA.md |
| **CNIL** | Délibérations DPIA-IA | https://www.cnil.fr/fr/approche-par-les-risques-dpiatec | Guide pour DPIA-IA.md (évaluation impact IA) |
| **ANSSI** (Cybersécurité) | Recommandations NIS 2 et conformité CSPS | https://www.anssi.gouv.fr/nis2 | Guide pour NIS2.md, ISO27001.md, CGS.md (mesures sécurité) |
| **Ministère Enseignement Supérieur** | Rapport Villani "Donner un sens à l'IA" | https://www.gouvernement.fr/rapport-villani | Guide pour IA act.md, ADIN.md (gouvernance IA responsable) |

### 3.2. Europe et International

| **Autorité** | **Document Officiel** | **URL** | **Application Seafarer** |
|---|---|---|---|
| **Commission Européenne** | Guidance AI Act (Article 29) | https://digital-strategy.ec.europa.eu/en/policies/ai-act | Guide pour IA act.md, ADIN.md, DPIA-IA.md |
| **CIGREF** (Association IT France) | Guide de Conformité à l'AI Act | https://www.cigref.fr/ | Guide pour IA act.md, ADIN.md (documentation technique) |
| **CJUE** (Cour Justice UE) | Arrêt Schrems II (C-311/18) | https://curia.europa.eu/juris/fiche.jsf?id=C:2020:559 | Jurisprudence pour CGV.md, DPA(Client).md (transferts données hors UE) |

---

## Article 4. Comment les Documents Seafarer s'appuient sur les Sources

### 4.1. Chaîne de Conformité RGPD

**SOURCE PRIMAIRE** → Règlement (UE) 2016/679 (RGPD)
↓
**DOCUMENTS SEAFARER** (en ordre d'implémentation)

1. **RGPD.md** (Art. 1-6)
   - S'appuie sur : RGPD Art. 1-6 (principes généraux, droits, obligations)
   - Explique : Obligations Seafarer comme RT/ST, droits des personnes (accès, rectification, suppression)
   - Référence CNIL : Guide RGPD pour SaaS

2. **Registre de traitement.md**
   - S'appuie sur : RGPD Art. 30 (obligation registre)
   - Explique : Inventaire complet des traitements RT/ST, durées de rétention
   - Complète RGPD.md : Formalisation opérationnelle des principes

3. **DPA(Client).md**
   - S'appuie sur : RGPD Art. 28 (sous-traitance), Art. 46 (transferts SCC)
   - Explique : Cadre contractuel avec clients, Clauses Contractuelles Types (SCC)
   - Complète Registre traitement.md : Formalisation contractuelle sous-traitance
   - Complète CGV.md : Encadrement légal des transferts hors UE

4. **DPIA-IA.md**
   - S'appuie sur : RGPD Art. 22 (décisions automatisées), Art. 35 (DPIA)
   - Explique : Évaluation d'impact IA, anonymisation données, Human-in-the-Loop obligatoire
   - Complète RGPD.md : Application spécifique aux systèmes IA
   - Complète IA act.md : Articulation RGPD + AI Act

**Résultat** : Couverture complète RGPD (théorique + opérationnelle + contractuelle + IA)

---

### 4.2. Chaîne de Conformité Intelligence Artificielle

**SOURCE PRIMAIRE** → Règlement (UE) 2024/1689 (AI Act) + Loi n°2024-1441 (ADIN)
↓
**DOCUMENTS SEAFARER** (en ordre d'implémentation)

1. **IA act.md**
   - S'appuie sur : AI Act Art. 1-70 (classification risques, obligations)
   - Explique : Classification Module 1 (Risque Limité), Module 2 (Risque Élevé)
   - Référence : Commission Européenne Guidance AI Act

2. **ADIN.md**
   - S'appuie sur : Loi n°2024-1441 (déclaration obligatoire France)
   - Explique : Informations obligatoires à déclarer à la CNIL
   - Complète IA act.md : Obligation française supplémentaire
   - S'appuie aussi sur : AI Act Art. 14 (Human-in-the-Loop), Art. 70 (droit contestation)

3. **DPIA-IA.md**
   - S'appuie sur : AI Act Art. 22 (interdiction décisions automatisées), RGPD Art. 35 (DPIA)
   - Explique : Évaluation d'impact conjointe RGPD + AI Act
   - Complète IA act.md : Analyse de risques détaillée
   - Complète ADIN.md : Documentation technique requise pour notification CNIL

4. **CGS.md** (Article 3 - Human-in-the-Loop)
   - S'appuie sur : AI Act Art. 14 (obligation intervention humaine)
   - Explique : Mécanisme bloquant avant terraform apply
   - Complète ADIN.md : Implémentation technique obligation AI Act

**Résultat** : Conformité AI Act (UE) + ADIN (France) avec documentation complète

---

### 4.3. Chaîne de Conformité Cybersécurité (NIS 2)

**SOURCE PRIMAIRE** → Directive (UE) 2022/2555 (NIS 2)
↓
**DOCUMENTS SEAFARER** (en ordre d'implémentation)

1. **NIS2.md**
   - S'appuie sur : NIS 2 Art. 1-50 (notification 24h/72h, mesures sécurité)
   - Explique : Classification Seafarer comme CSPS, obligation notification ANSSI
   - Référence ANSSI : Recommandations NIS 2 officielles

2. **ISO27001.md**
   - S'appuie sur : Norme ISO/IEC 27001:2022 (10 clauses PDCA)
   - Explique : Gouvernance SMSI, audit, rôles responsabilités
   - Complète NIS2.md : Implémentation technique des obligations NIS 2
   - Référence ANSSI : ANSSI valide conformité ISO 27001

3. **CGS.md** (Article 4 - Mesures Techniques)
   - S'appuie sur : NIS 2 Art. 20 (mesures sécurité minimales)
   - Explique : Chiffrement AES-256, MFA obligatoire, isolation IAM
   - Complète ISO27001.md : Implémentation opérationnelle spécifique à Seafarer

4. **SLA.md** (Article 5 - Engagement Service)
   - S'appuie sur : NIS 2 Art. 18 (continuité services)
   - Explique : SLA 99.9%, procédure incident NIS 2 intégrée
   - Complète CGS.md : Engagement client sur disponibilité

**Résultat** : Conformité NIS 2 (notification ANSSI 24h/72h) garantie par ISO 27001

---

### 4.4. Chaîne de Conformité Commerciale (LCEN)

**SOURCE PRIMAIRE** → Loi n°2004-575 (LCEN) + Code du Commerce
↓
**DOCUMENTS SEAFARER** (en ordre d'implémentation)

1. **CGU.md** (Article 2 - Mentions Légales)
   - S'appuie sur : LCEN Art. 1 (mentions légales obligatoires)
   - Explique : Identification Seafarer, responsable, contact juridique
   - Complète : Base du contrat utilisateur

2. **CGV.md**
   - S'appuie sur : LCEN Art. 19 (droit rétractation 14j)
   - S'appuie sur : Code du Commerce Art. 1240-1246 (limitation responsabilité)
   - S'appuie sur : RGPD Art. 46 + Arrêt Schrems II (transferts hors UE)
   - Explique : Conditions commerciales, prix, services, droit rétractation
   - Complète CGU.md : Détails commerciaux et légaux

3. **CGS.md** (Article 3 - Transparence IA)
   - S'appuie sur : AI Act Art. 50 (documentation transparence)
   - Explique : Information clients sur utilisation IA, droit contestation
   - Complète CGV.md : Obligations spécifiques systèmes IA

4. **EtudeDeFaisabilité.md** (Aspect 7)
   - S'appuie sur : LCEN Art. 19, DGCCRF (autorité contrôle France)
   - Explique : Audit conformité LCEN/CGU/CGV
   - Vérifie : Tous éléments contractuels

**Résultat** : Plateforme entièrement conforme LCEN + droit français

---

### 4.5. Chaîne de Conformité Propriété Intellectuelle

**SOURCE PRIMAIRE** → Code de la Propriété Intellectuelle (France) + Directive UE 2016/943
↓
**DOCUMENTS SEAFARER**

1. **PI.md** (Article 2 - Attribution)
   - S'appuie sur : Code du Travail Art. L611-7 (créations salariés)
   - Explique : Code Terraform appartient Client, System Prompts appartient Seafarer
   - Complète : CGU.md/CGV.md (clause propriété incluse contrats)

2. **PI.md** (Article 5 - Secrets Commerciaux)
   - S'appuie sur : Directive UE 2016/943 (protection secrets commerciaux)
   - Explique : Protection System Prompts, architectures, données anonymisées
   - Complète NIS2.md : Aspect confidentiel données

3. **PI.md** (Article 3 - Open Source)
   - S'appuie sur : Code CPI (droit d'auteur composants)
   - Explique : Audit licences (MIT, Apache 2.0 autorisées; GPL v3, AGPL interdites)
   - Complète CGS.md : Transparent clients sur composants utilisés

**Résultat** : Propriété intellectuelle sécurisée (interne + client + tiers)

---

## Article 5. Interdépendances Entre Documents (Matrice de Conformité)

### Lecture de la matrice :
- **Ligne** = Document source
- **Colonne** = Documents qui le complètent/renforcent
- **Cellule remplie** = Lien de dépendance

| Document Source | RGPD.md | NIS2.md | IA act.md | CGU.md | CGV.md | CGS.md | SLA.md | PI.md | EtudeFaisabilité.md |
|---|---|---|---|---|---|---|---|---|---|
| **RGPD.md** | — | Applique droits données | Décisions automatisées | Mentions légales | Transferts (SCC) | Mesures sécurité | Rétention 12m | DPA traitement | Audit conformité |
| **NIS2.md** | Notification 72h (RGPD Art. 34) | — | Human-in-Loop sécurise IA | Transparence incidents | Incident client | Chiffrement AES-256 | SLA 99.9% | — | Certification ISO 27001 |
| **IA act.md** | Art. 22 (DPIA-IA) | Mesures sécurité IA | — | Mention usage IA | Droit contestation | Human-in-the-Loop | Disponibilité service | Code généré client | Budget audit IA |
| **CGU.md** | Base contrat données | Transparence sécurité | Transparence IA | — | Complément détail | Spécifications techniques | Limites service | Propriété code | Conformité commerciale |
| **CGV.md** | DPA inclus | Incident management | Droit contestation IA | Cohérence termes | — | Services détaillés | Crédits compensation | Propriété Terraform | Responsabilité civile |
| **CGS.md** | Sécurité données | Notification ANSSI | Human-in-the-Loop | Détail services | Services détaillés | — | Engagement SLA | Audit licences | Audit technique |
| **SLA.md** | Rétention logs 12m | Continuité service | Disponibilité IA | Limites service | Crédits service | Engagement technique | — | — | Disponibilité cible |
| **PI.md** | Données anonymisées | Secrets commerciaux | System Prompts propriété | Propriété mention | Propriété code | Open source audit | — | — | Budget audit PI |
| **EtudeFaisabilité.md** | Audit RGPD | Audit NIS2/ISO 27001 | Audit IA Act/ADIN | Audit LCEN | Audit LCEN | Audit technique | Audit disponibilité | Audit PI | — |

---

## Article 6. Résumé : Comment les Documents se Complètent

### Par Domaine

**🔐 RGPD** : RGPD.md → Registre → DPA → DPIA-IA → CGU/CGV/CGS
- Chaque niveau plus détaillé/opérationnel que le précédent
- DPIA-IA articule RGPD + AI Act

**🛡️ CYBERSÉCURITÉ** : NIS2.md → ISO27001.md → CGS.md (mesures) → SLA.md (engagement)
- Stratégie → Gouvernance → Implémentation technique → Engagement client

**🤖 INTELLIGENCE ARTIFICIELLE** : IA act.md → ADIN.md → DPIA-IA.md → CGS.md (Human-in-Loop)
- Réglementation UE → Obligation France → Évaluation impact → Implémentation

**📜 CONTRATS CLIENTS** : CGU.md → CGV.md → CGS.md → SLA.md
- Mentions légales → Conditions commerciales → Spécifications techniques → Engagement service

**💼 PROPRIÉTÉ INTELLECTUELLE** : PI.md (seul document complet)
- Interne + Client + Tiers (open source)

**✅ SYNTHÈSE** : EtudeDeFaisabilité.md
- Audit transversal de tous les domaines
- Budget confiance par domaine
- Calendrier implémentation

---

**Tous les documents Seafarer s'appuient sur sources OFFICIELLES et se COMPLÈTENT logiquement.**

**Chaque document renforce les autres (interdépendances mappées ci-dessus).**


