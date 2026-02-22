# Architecture du Cocon Sémantique — Infranat.fr

## Principe

Le cocon sémantique est une méthode d'architecture de contenu créée par Laurent Bourrelly. Elle consiste à organiser les pages d'un site en silos thématiques hiérarchisés, reliés par un maillage interne stratégique.

**Objectif** : Renforcer l'autorité thématique d'Infranat sur ses piliers métier (infogérance, cybersécurité, cloud, sauvegarde, télécom, migration, IT durable) et capter du trafic qualifié sur des requêtes longue traîne.

---

## Structure en 3 niveaux

```
Page pilier (Niveau 1)
  └── Pages intermédiaires (Niveau 2)
        └── Pages longue traîne (Niveau 3)
```

### Niveau 1 — Pages Piliers (7 pages)
Pages de référence pour chaque thématique principale. Elles centralisent l'autorité et redistribuent le jus SEO vers les sous-pages.

### Niveau 2 — Pages Intermédiaires (25 pages)
Sous-thèmes majeurs de chaque pilier. Elles approfondissent un aspect spécifique et maillent vers le pilier et les pages longue traîne.

### Niveau 3 — Pages Longue Traîne (58 pages)
Pages ultra-ciblées répondant à une intention de recherche précise. Faible concurrence, fort taux de conversion.

**Total : 90 pages**

---

## Les 7 Cocons

| # | Cocon | Pilier (N1) | N2 | N3 | Total |
|---|-------|------------|-----|-----|-------|
| 1 | Infogérance informatique | 1 | 4 | 10 | 15 |
| 2 | Cybersécurité entreprise | 1 | 4 | 8 | 13 |
| 3 | Cloud et hébergement | 1 | 4 | 8 | 13 |
| 4 | Sauvegarde et PRA | 1 | 3 | 8 | 12 |
| 5 | Télécom et VoIP | 1 | 3 | 7 | 11 |
| 6 | Migration IT | 1 | 3 | 9 | 13 |
| 7 | Informatique durable | 1 | 4 | 8 | 13 |
| | **TOTAL** | **7** | **25** | **58** | **90** |

---

## Logique de maillage interne

```
[N1 Pilier] ←→ [N2 Intermédiaire]
                    ↕
              [N3 Longue traîne]
```

**Règles de maillage :**
1. Chaque page N3 lie vers sa page N2 parente ET vers le pilier N1
2. Chaque page N2 lie vers le pilier N1 et vers ses pages N3 enfants
3. Chaque pilier N1 lie vers toutes ses pages N2
4. Liens contextuels entre pages N3 du même cocon (maillage horizontal)
5. Liens transversaux entre cocons sur les sujets connexes (ex: cybersécurité ↔ sauvegarde)

---

## Arborescence complète

### COCON 1 : Infogérance informatique (15 pages)

**N1** : `infogerance-informatique.html`
- **N2** : `support-informatique-entreprise.html`
  - N3 : `support-informatique-niveau-1-2-3.html`
  - N3 : `ticketing-gestion-incidents.html`
  - N3 : `helpdesk-externalise-avantages.html`
- **N2** : `maintenance-informatique-preventive.html`
  - N3 : `gestion-parc-informatique.html`
  - N3 : `onboarding-collaborateur-it.html`
  - N3 : `cout-infogerance-pme.html`
- **N2** : `supervision-reseau-24-7.html`
  - N3 : `monitoring-serveurs-entreprise.html`
  - N3 : `infogerance-proactive-vs-reactive.html`
- **N2** : `externalisation-informatique-pme.html`
  - N3 : `contrat-infogerance-que-verifier.html`
  - N3 : `teletravail-support-informatique.html`

### COCON 2 : Cybersécurité entreprise (13 pages)

**N1** : `cybersecurite-entreprise.html`
- **N2** : `protection-ransomware.html`
  - N3 : `ransomware-que-faire.html`
  - N3 : `edr-vs-antivirus.html`
- **N2** : `securite-email-anti-phishing.html`
  - N3 : `phishing-comment-reconnaitre.html`
  - N3 : `politique-mots-de-passe-entreprise.html`
- **N2** : `firewall-entreprise.html`
  - N3 : `zero-trust-securite.html`
  - N3 : `audit-securite-informatique.html`
- **N2** : `sensibilisation-cybersecurite.html`
  - N3 : `rgpd-securite-donnees.html`
  - N3 : `assurance-cyber-entreprise.html`

### COCON 3 : Cloud et hébergement (13 pages)

**N1** : `cloud-entreprise.html`
- **N2** : `migration-cloud.html`
  - N3 : `cout-migration-cloud.html`
  - N3 : `cloud-prive-vs-public.html`
- **N2** : `hebergement-serveur-dedie.html`
  - N3 : `hebergement-donnees-france.html`
  - N3 : `souverainete-donnees-cloud.html`
- **N2** : `microsoft-365-entreprise.html`
  - N3 : `office-365-vs-google-workspace.html`
  - N3 : `iaas-paas-saas-differences.html`
- **N2** : `google-workspace-entreprise.html`
  - N3 : `virtualisation-serveurs.html`
  - N3 : `cloud-act-risques-entreprise.html`

### COCON 4 : Sauvegarde et PRA (12 pages)

**N1** : `sauvegarde-donnees-entreprise.html`
- **N2** : `plan-reprise-activite.html`
  - N3 : `pra-vs-pca-differences.html`
  - N3 : `rto-rpo-definition.html`
  - N3 : `cout-perte-donnees-entreprise.html`
- **N2** : `sauvegarde-externalisee.html`
  - N3 : `regle-sauvegarde-3-2-1.html`
  - N3 : `sauvegarde-immuable.html`
  - N3 : `sauvegarde-cloud-vs-locale.html`
- **N2** : `sauvegarde-microsoft-365.html`
  - N3 : `test-restauration-sauvegarde.html`
  - N3 : `ransomware-sauvegarde-protection.html`

### COCON 5 : Télécom et VoIP (11 pages)

**N1** : `telecom-entreprise-voip.html`
- **N2** : `telephonie-ip-entreprise.html`
  - N3 : `voip-vs-telephonie-classique.html`
  - N3 : `trunk-sip-definition.html`
  - N3 : `cout-telephonie-ip.html`
- **N2** : `fibre-pro-entreprise.html`
  - N3 : `fibre-dediee-vs-mutualisee.html`
  - N3 : `standard-telephonique-virtuel.html`
- **N2** : `communication-unifiee.html`
  - N3 : `teams-telephonie-integration.html`
  - N3 : `visioconference-entreprise.html`

### COCON 6 : Migration IT (13 pages)

**N1** : `migration-informatique-entreprise.html`
- **N2** : `migration-serveur.html`
  - N3 : `migration-active-directory.html`
  - N3 : `migration-messagerie-entreprise.html`
  - N3 : `migration-windows-11.html`
- **N2** : `changement-prestataire-informatique.html`
  - N3 : `audit-it-pre-migration.html`
  - N3 : `migration-sans-coupure.html`
  - N3 : `migration-erp-accompagnement.html`
- **N2** : `conduite-changement-it.html`
  - N3 : `demenagement-informatique.html`
  - N3 : `modernisation-infrastructure-it.html`
  - N3 : `migration-zero-downtime.html`

### COCON 7 : Informatique durable (13 pages)

**N1** : `informatique-durable-entreprise.html`
- **N2** : `green-it-strategie.html`
  - N3 : `bilan-carbone-numerique.html`
  - N3 : `datacenter-eco-responsable.html`
- **N2** : `recyclage-materiel-informatique.html`
  - N3 : `deee-recyclage-obligations.html`
  - N3 : `reconditionnement-informatique.html`
- **N2** : `numerique-responsable.html`
  - N3 : `label-numerique-responsable.html`
  - N3 : `teletravail-impact-environnemental.html`
- **N2** : `politique-impression-eco.html`
  - N3 : `allongement-duree-vie-materiel.html`
  - N3 : `sobriete-numerique-entreprise.html`
