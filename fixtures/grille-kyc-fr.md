# Grille KYC minimale — droit français

> Grille de démonstration pour la série Early Brief. Couvre les fondamentaux
> d'une politique LCB-FT simplifiée. Ne se substitue pas à la politique
> interne d'un établissement assujetti.

## Facteurs de risque et scoring

Chaque facteur est scoré individuellement (faible / moyen / élevé).
Le score global est le maximum des scores individuels : un seul facteur
élevé entraîne un score global élevé.

### F1 — Juridiction (art. L.561-10 CMF)
- Faible : UE, EEE, équivalents GAFI
- Moyen : pays non listé mais non à haut risque
- Élevé : pays tiers à haut risque (liste UE, liste GAFI grise/noire,
  arrêté ministériel français)

### F2 — Type d'entité (arrêté du 6 janvier 2021)
- Faible : SAS, SARL, SA à actionnariat simple
- Moyen : SCI, association, GIE
- Élevé : fiducie, trust, fondation, entité à forme juridique étrangère
  non reconnue

### F3 — Opacité actionnariale (art. L.561-5-1, R.561-1 CMF, seuil 25 %)
- Faible : chaîne de détention ≤ 2 niveaux, tous BO identifiés, sources
  concordantes (RBE INPI, Kbis, statuts)
- Moyen : 3+ niveaux ou source manquante
- Élevé : BO non identifiable, juridiction opaque dans la chaîne,
  incohérence entre sources

### F4 — Exposition PPE (art. L.561-10, R.561-18 CMF)
- Faible : aucune PPE déclarée, aucun hit screening
- Moyen : PPE proche (famille, associé d'affaires)
- Élevé : PPE directe confirmée

### F5 — Sanctions (règlement UE, art. L.562-1 CMF)
- Tout hit confirmé = score global élevé + gel immédiat + déclaration
  TRACFIN sans délai
- Aucun hit = neutre (ne réduit pas le score global)

### F6 — Adverse media
- Faible : aucun résultat pertinent
- Moyen : mentions dans la presse sans lien direct avec la criminalité
  financière
- Élevé : mentions liées au blanchiment, à la corruption, au financement
  du terrorisme, ou à la fraude fiscale

### F7 — Secteur d'activité (arrêté du 6 janvier 2021)
- Faible : conseil, services aux entreprises, technologies
- Moyen : immobilier, commerce international, négoce
- Élevé : métaux précieux, art, jeux, crypto-actifs, défense

### F8 — Clarté de l'origine des fonds (art. L.561-5-1 CMF)
- Faible : origine documentée et cohérente (fonds propres + pièce,
  revenus salariaux + avis d'imposition)
- Moyen : déclaration sans pièce justificative
- Élevé : incohérence, refus de justifier, ou montant sans rapport avec
  l'activité déclarée

## Agrégation
Score global = max(F1, F2, F3, F4, F5, F6, F7, F8).
Si F5 (sanctions) = hit confirmé : score global = élevé, escalade immédiate.

## Documents requis par type d'entité (SAS) et niveau de risque

### Risque faible
- Kbis de moins de 3 mois
- Statuts à jour
- Pièce d'identité du représentant légal
- Déclaration des bénéficiaires effectifs (RBE ou formulaire interne)

### Risque moyen — documents supplémentaires
- Justificatif d'origine des fonds
- Organigramme actionnarial
- Pièce d'identité de chaque BO détenant ≥ 25 %

### Risque élevé — documents supplémentaires
- Justificatif d'origine des fonds ET du patrimoine
- Avis d'imposition ou bilan certifié
- Note interne motivant l'acceptation de la relation d'affaires
- Validation par le responsable conformité avant entrée en relation

## Statuts documentaires
- reçu : document présent et exploitable
- manquant : document non fourni
- expiré : document fourni mais hors délai de validité
- illisible : document fourni mais inexploitable
- incohérent : document fourni mais en contradiction avec une autre pièce

## Disposition
- accepter : risque faible ou moyen, tous documents reçus, aucune règle
  d'escalade déclenchée
- demander_documents : documents manquants ou expirés
- escalader_EDD : risque élevé, ou PPE, ou adverse media significatif
- refuser_recommandé : hit sanctions, ou incohérence grave non résolue
