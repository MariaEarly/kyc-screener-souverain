# KYC Screener — portage souverain (Mistral)

Portage souverain du template `kyc-screener` d'Anthropic (Apache-2.0). Le
pipeline reprend la structure du KYC Screener d'Anthropic et en remplace les
composants par une pile européenne :

- le modèle **Claude** est remplacé par **Mistral** ;
- les sources de données anglo-saxonnes sont remplacées par **Pappers**
  (registre officiel français) et **OpenSanctions** interrogé **en local** ;
- la pièce d'identité du représentant légal peut être fournie sous forme de
  **justificatif France Identité**.

Le ou les documents client sont lus directement sur le poste et ne sont pas
transmis à la chaîne de construction de l'outil.

## Ce que fait le pipeline

Le script `src/pipeline_reel.py` enchaîne quatre étapes sur un dossier
d'onboarding :

1. **Lecture documentaire (Mistral)** — extraction des champs structurés de
   l'entité et des dirigeants à partir des documents fournis (Kbis, justificatif
   France Identité, RBE…). Les formats `.txt` et `.pdf` sont acceptés ; le texte
   des PDF est extrait avec `pdfplumber`.
2. **Vérification registre (Pappers)** — interrogation de l'API Pappers avec le
   SIREN extrait, puis comparaison entre les données déclarées et les données
   officielles (dénomination, dirigeants, adresse…). Étape optionnelle : sautée
   si aucune clé Pappers n'est fournie.
3. **Screening sanctions (OpenSanctions, local)** — criblage de l'entité et des
   dirigeants contre la base OpenSanctions par correspondance approximative
   (`rapidfuzz`). Le criblage est effectué **localement** : aucun nom n'est
   transmis à l'extérieur après le téléchargement initial de la base.
4. **Verdict (Mistral)** — application de la grille de règles KYC française
   (`fixtures/grille-kyc-fr.md`) et production du verdict : score de risque par
   facteur, vérification documentaire, résultats du screening, disposition
   recommandée et, le cas échéant, note d'escalade.

Le pipeline recommande une disposition ; il ne décide pas.

## Prérequis

- **Python 3.9 ou supérieur.**
- **Compte Mistral (offre Scale)** avec une clé API (`MISTRAL_API_KEY`). Pour un
  déploiement souverain, un endpoint UE peut être visé via `MISTRAL_BASE_URL`.
- **Clé API Pappers** (`PAPPERS_API_KEY`) pour l'étape de vérification registre.
  Optionnelle : sans elle, l'étape 2 est sautée et le pipeline continue.
- **Base OpenSanctions** : le fichier de sanctions est téléchargé
  automatiquement au premier lancement depuis `data.opensanctions.org` vers
  `data/` (environ 62 Mo). Les lancements suivants réutilisent la copie locale.
- Dépendances Python : `mistralai`, `rapidfuzz`, `jsonschema`, `pdfplumber`.

## Installation

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install mistralai rapidfuzz jsonschema pdfplumber
```

## Lancement

```bash
export MISTRAL_API_KEY=...        # requis
export PAPPERS_API_KEY=...        # optionnel (étape 2 sautée si absente)
export MISTRAL_BASE_URL=...       # optionnel (endpoint UE souverain)

python3 src/pipeline_reel.py chemin/vers/kbis.pdf chemin/vers/justificatif-france-identite.pdf
```

Un ou plusieurs documents peuvent être passés en argument (Kbis, justificatif
France Identité, RBE…), aux formats `.txt` ou `.pdf`. Les clés API sont
transmises par variables d'environnement et ne sont jamais écrites sur le
disque.

## Souveraineté

Par défaut, l'API Mistral est jointe via son endpoint commercial (transitant par
une infrastructure CDN). Pour un déploiement souverain, renseigner
`MISTRAL_BASE_URL` avec l'endpoint UE retenu. Le screening OpenSanctions est
local par construction : seule la base de référence est téléchargée. Pappers est
un service français.

## Licence

Ce projet est publié sous licence **Apache-2.0** (voir `LICENSE` et `NOTICE`). Il
dérive du template `kyc-screener` d'Anthropic, lui-même sous Apache-2.0.

Apache-2.0 ne cède aucun droit de marque. Les noms « kyc-screener »,
« Anthropic », « Mistral », « Pappers » et « OpenSanctions » sont employés à
titre descriptif ; ce projet n'est pas un produit de ces sociétés.
