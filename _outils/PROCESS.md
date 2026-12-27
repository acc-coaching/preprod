# Site ACC — process de mise à jour

Référence du circuit de publication de acc-coaching.fr. Mis à jour le 31 octobre 2026 (v2 : sources Qualiopi, contrôle des documents ; médiateur CM2C).

## Les deux environnements

| Environnement | Dépôt GitHub | Adresse | Indexation |
| --- | --- | --- | --- |
| Préprod | `acc-coaching/preprod` | https://preprod.acc-coaching.fr | Interdite (balise `noindex` sur chaque page, `robots.txt` en `Disallow`) |
| Prod | `acc-coaching/prod` | https://acc-coaching.fr | Autorisée |

Adresse officielle : **acc-coaching.fr**, sans www. Les canoniques, le sitemap et les
partages sociaux pointent tous vers elle, y compris depuis la préprod.

Hébergement : GitHub Pages, publication depuis la branche `main`, HTTPS forcé.
DNS chez Squarespace : quatre `A` et quatre `AAAA` GitHub sur l'apex, `CNAME` `www` et
`preprod` vers `acc-coaching.github.io`. **Les enregistrements MX, SPF et DKIM portent
la messagerie Google Workspace : on n'y touche jamais.**

La préprod est la seule source. On ne modifie jamais la prod directement : elle est
reconstruite à chaque promotion à partir de la préprod validée.

## Les six étapes d'une mise à jour

| Étape | Qui | Ce qui est vérifié |
| --- | --- | --- |
| 1. Brief | Christophe et Claude | Contenu, pièces, pages visées. Repérage des données personnelles dans les documents fournis |
| 2. Modification en préprod | Claude | Les règles éditoriales de la mise à jour sont ajoutées à `regles.py` **avant** la modification |
| 3. Tests puis publication en préprod | Claude | `verifier.py --env preprod` sans échec, puis contrôle en ligne dans Chrome |
| 4. Validation préprod | Christophe | Récapitulatif page par page fourni par Claude. Feu vert explicite : « go prod » |
| 5. Promotion vers la prod | Claude | `promouvoir.py` : répétition à blanc, puis publication si tous les tests passent en mode prod |
| 6. Contrôle de la prod | Claude puis Christophe | Contrôle en ligne dans Chrome, puis validation finale |

## Les sources Qualiopi

Les données Qualiopi publiées sur le site viennent du dossier de Christophe
`OneDrive\Documents\00.ACC\00.Pilotage\Qualiopi-ICF-BPF-NDA-EDOF\Qualiopi` (renommé le 27/12/2026), toujours dans
la version la plus récente, jamais dans `ZZ.Archives`.

| Donnée publiée | Source |
| --- | --- |
| Indicateurs des bilans (direct et sous-traitance) et des formations en direct | `10.Transverse/20.Information du public/AAAAMMJJ-ACC-Information du public.docx` |
| Indicateurs de la formation au management en sous-traitance | `30.Formation/90.Sous-traitance Opale Conseil/20.Indicateurs de satisfaction des participants/` |
| Documents téléchargeables | PDF exportés à côté de chaque .docx, liste et chemins dans `regles.py` (`DOCUMENTS`) |
| Affiche de la politique d'accessibilité | `10.Transverse/70.Situation de handicap/30.RHF-Politique accessibilité-I1-I26/`, affiche RHF de l'année |

Modalités du bilan : le site annonce « en présentiel ou 100 % à distance sur Google Meet »,
sans détailler les cas (décision du 25/10/2026).

Règles de publication : les plateformes et donneurs d'ordre ne sont jamais nommés (« un
opérateur national de bilans de compétences », « un organisme de formation »), les prénoms
des formateurs partenaires ne sont jamais repris, le nom d'auteur hérité du modèle Word est
remplacé par « ACC » dans les métadonnées des PDF. Les procédures internes (dont la procédure de
prévention des violences) ne sont pas publiées : le site reprend le paragraphe du programme.

## Les outils (dossier `_outils/` du dépôt préprod)

Le dossier commence par un tiret bas : GitHub Pages ne le publie pas, et il n'est jamais
recopié en prod.

`config.py` décrit les deux environnements. C'est la seule source de vérité pour le
domaine, le `CNAME` et le `robots.txt` de chaque environnement.

`regles.py` contient les règles éditoriales : vocabulaire proscrit, contenus attendus,
écarts admis. Chaque décision de Christophe y devient une règle. C'est le seul fichier
qui évolue d'une mise à jour à l'autre.

`verifier.py` exécute les contrôles : environnement (indexation, domaine, sitemap),
contenu, liens, documents téléchargeables (présence, métadonnées, vocabulaire du texte des
PDF), et rendu de chaque page dans un navigateur à
390, 760, 1100 et 1440 px. Un échec bloque la publication. Un écart admis par Christophe
apparaît en alerte sans bloquer ; un écart admis en préprod seulement bloque la mise en prod
tant qu'il n'est pas tranché.

`promouvoir.py` reconstruit la prod depuis la préprod validée : il refuse de partir si la
préprod locale diffère de celle en ligne, retire la balise `noindex`, régénère le `CNAME`
et le `robots.txt` de prod, puis relance tous les tests en mode prod. Sans l'option
`--publier`, il s'arrête avant l'envoi.

`controle-en-ligne.js` contrôle un environnement en ligne depuis Chrome : chaque page du
sitemap répond, indexation conforme à l'environnement, canonique correcte, documents
téléchargeables présents, outils internes non exposés.

Le fichier Excel de suivi des versions est mis à jour à chaque mise en production et renommé à la date de cette mise à jour (`AAAAMMJJ-ACC-Site internet-Suivi des versions.xlsx`).

`journal.md` trace chaque mise à jour : date, contenu, commits préprod et prod, résultats
des tests.

## Retour arrière

Si la prod pose problème après publication : `git revert` du dernier commit de prod,
puis envoi. Le site revient à la version précédente en une à deux minutes.

## Points ouverts

**Données structurées `schema.org`.** Absentes du dépôt, à porter dans une passe dédiée.

**Redirection de www.** `www.acc-coaching.fr` doit rediriger vers `acc-coaching.fr`. Le
DNS est en place ; à diagnostiquer côté GitHub.

**Accords de sous-traitance (RGPD).** Tally, Calendly, Google et GitHub traitent des données
personnelles pour le compte d'ACC : conserver l'accord de chacun (article 28 du RGPD) avec le
registre des traitements.

**Numéro de TVA.** `FR 02 880 612 395`, affiché dans les mentions légales, à vérifier.

**Ashurst Perkins Coie.** Mission en cours : à ajouter aux références (Conseil et cabinets d'avocats) vers mars-avril 2027, après accord de Christophe. Retirer alors la règle qui l'interdit dans `regles.py`.

**Formulaire Tally.** À intégrer en cadre dans la page Contact plutôt qu'en lien sortant.

**Séance photo.** Prévue en janvier 2027 ; les deux portraits actuels seront remplacés.

**Référencement.** Déclarer le site dans Google Search Console avec
`https://acc-coaching.fr/sitemap.xml`, et créer la fiche Google Business Profile.
