# Rétractation Commande : module de rétractation PrestaShop gratuit et open source

![PrestaShop 1.7 → 9](https://img.shields.io/badge/PrestaShop-1.7%20%E2%86%92%209-blue) [![Téléchargements](https://img.shields.io/github/downloads/zenmod40/retractationcommande/total.svg)](https://github.com/zenmod40/retractationcommande/releases) [![Version](https://img.shields.io/github/v/release/zenmod40/retractationcommande)](https://github.com/zenmod40/retractationcommande/releases/latest)
![License: OSL 3.0](https://img.shields.io/badge/License-OSL--3.0-blue)

> **[Télécharger le ZIP](https://github.com/zenmod40/retractationcommande/releases/latest)** · [Page du module](https://zm40.com/retractation) · [Documentation](https://zm40.com/retractation/documentation) · [Changelog](retractationcommande/CHANGELOG.md) · [Démo](https://demo.zm40.fr/)

Depuis le **19 juin 2026**, une boutique qui vend en ligne à des particuliers doit leur proposer une
fonctionnalité de rétractation gratuite, visible et facile d'accès (**ordonnance n°2026-2, décret
n°2026-3**). Les retours produits de PrestaShop n'y suffisent pas. Ce module ajoute ce qui manque : bouton « Se rétracter », formulaire type,
accusé de réception PDF, suivi des demandes par le service client.

**Compatibilité :** PrestaShop **1.7.6 → 9.x** · PHP 7.2 → 8.3.

![Page de rétractation : les commandes du client, chacune avec son bouton et son délai](https://zm40.com/assets/img/retractationcommande/retractation-commandes.webp)

## Ce que fait le module

**Pour le client**
- Lien « Exercer mon droit de rétractation » en pied de page, bouton « Se rétracter » dans « Mes commandes » et sur le détail de la commande.
- Parcours sans compte pour les commandes passées en invité : e-mail et référence de commande.
- Formulaire type prérempli, avec choix des produits et des quantités, motif facultatif et photos facultatives.
- Accusé de réception PDF, envoyé aussitôt par e-mail.
- Bon de retour prérempli après validation de la demande, et bon de retour vierge à imprimer.

**Pour le service client**
- Liste des demandes dans **SAV > Rétractations** : conforme, refusée, remboursée ou classée sans suite.
- Historique de chaque demande, et rappel sur la fiche de la commande.
- Retour produit natif de PrestaShop créé et tenu à jour avec la demande.

**Pour le marchand**
- Clause CGV prête à copier, et CGV jointes en PDF à l'e-mail de confirmation de commande (option).
- Règles de retour par groupe de clients, par exemple pour les professionnels.
- Rôle de chaque statut de commande réglable : livré, expédié ou bloquant.
- Huit langues pour tout ce que voit le client : français, anglais, allemand, espagnol, italien, néerlandais, polonais, portugais. La page de configuration est en français.

Le détail de chaque version est dans le [changelog](retractationcommande/CHANGELOG.md).

## Installation

1. Téléchargez le ZIP de la [dernière version](https://github.com/zenmod40/retractationcommande/releases/latest). Il est aussi disponible sur [zm40.com](https://zm40.com/retractation).
2. Dans le back-office, ouvrez le gestionnaire de modules et téléversez le ZIP.
3. Dans la configuration, renseignez l'e-mail du service client, l'adresse et la procédure de retour, puis copiez la **clause CGV** dans vos conditions générales de vente.
4. Vérifiez l'onglet **Mapping des statuts**. Le délai de 14 jours part de l'entrée de la commande dans un statut « Livré » : seuls les statuts qui désignent une vraie réception doivent y être cochés.
5. Laissez les **retours produits** de PrestaShop activés, pour que le client suive son retour dans son compte.

> **Depuis les sources :** clonez le dépôt et zippez le dossier `retractationcommande/`. C'est ce dossier, et lui seul, qui s'installe dans PrestaShop.

## Pourquoi les retours natifs de PrestaShop ne suffisent pas

PrestaShop a un système de retours produits, et le module s'appuie dessus. Mais seul, il lui manque :

- le décompte à partir du **lendemain** de la livraison, prolongé au premier jour ouvrable si l'échéance tombe un samedi, un dimanche ou un jour férié ;
- le formulaire type de rétractation (annexe de l'article R221-1) ;
- l'**accusé de réception**, obligatoire quand la demande passe par le site (art. L221-21) ;
- la demande possible **avant livraison**, le droit étant ouvert dès la conclusion du contrat (art. L221-18).

Pour aller plus loin : [Bouton de rétractation obligatoire : PrestaShop est-il en règle ?](https://zm40.com/blog/bouton-retractation-obligatoire-prestashop)

## Parcours d'une demande

1. Le client ouvre le formulaire depuis son compte, ou depuis la page de rétractation.
2. Il choisit les produits et confirme. La demande est enregistrée avec sa date limite, le retour natif est créé, l'accusé de réception part par e-mail et le service client est prévenu.
3. Le service client vérifie la demande, puis :
   - **Conforme** : le client reçoit la procédure de retour, avec son bon de retour si l'option est active ;
   - **Refuser** : le motif est obligatoire et communiqué au client ;
   - **Classer sans suite** : pour une demande abandonnée par le client, sans e-mail.
4. Une fois le retour contrôlé, **Marquer remboursée** clôt la demande. Le remboursement lui-même se fait depuis la fiche de la commande, comme d'habitude.

![Une demande dans le back-office : date limite, produits, points de contrôle, boutons valider et refuser](https://zm40.com/assets/img/retractationcommande/retractation-demande-sav.webp)

## Correspondance entre la loi et le module

| Exigence | Dans le module |
|---|---|
| Délai de 14 jours, à partir du lendemain de la livraison (L221-18) | Calculé depuis l'entrée de la commande dans un statut « Livré » |
| Prolongation si l'échéance tombe un samedi, un dimanche ou un jour férié | Jours fériés de métropole calculés chaque année |
| Droit ouvert dès la conclusion du contrat | Bouton visible avant livraison (option, active par défaut) |
| Formulaire type (annexe R221-1) | Prérempli : vendeur, commande, produits, client, date |
| Pas d'obligation de motiver | Motif facultatif, et c'est écrit |
| Accusé de réception si la demande passe par le site (L221-21) | PDF envoyé par e-mail dès l'enregistrement |
| Contrat confirmé sur un support durable, CGV comprises (L221-13) | CGV en PDF jointes à la confirmation de commande (option, inactive par défaut) |
| Remboursement sous 14 jours, différé au plus tard jusqu'à la récupération du bien ou la preuve de son expédition (L221-24) | Rappelé au client et sur l'écran du service client |
| Exceptions, produits sur mesure ou descellés par exemple (L221-28) | Produits et catégories à signaler : le client et le service client sont avertis, la décision reste humaine |

Les jours fériés propres à l'Alsace-Moselle et à l'outre-mer ne sont pas pris en compte. Ils peuvent s'ajouter dans `RetractationDelai::getFrenchHolidays()`.

## Pour les développeurs

```
retractationcommande/
├── retractationcommande.php        # hooks, configuration, installation, clause CGV
├── classes/
│   ├── RetractationDelai.php       # délai légal et jours fériés
│   ├── RetractationRequest.php     # demande, éligibilité, lien avec le retour natif
│   ├── RetractationRules.php       # règles de retour par groupe de clients
│   ├── RetractationWorkflow.php    # gestes du service client, appelables par un autre module
│   ├── RetractationPhoto.php       # photos jointes, validées puis réencodées
│   └── RetractationPdf.php         # accusé de réception, bons de retour, CGV en PDF
├── controllers/                    # formulaire et parcours invité, SAV > Rétractations
├── views/                          # gabarits, JavaScript et CSS
├── translations/                   # textes de la boutique
├── mails/                          # e-mails en HTML et en texte, 8 langues
└── upgrade/                        # mises à jour de la base
```

- **`RetractationWorkflow`** : `accept()`, `refuse()`, `markRefunded()` et `close()` font les mêmes gestes que le back-office, e-mails et retour natif compris.
- **Hook `actionRetractationcommandeEligibility`** : un module qui traite lui-même la rétractation d'une commande, une marketplace par exemple, peut la réclamer.

## Auteur

Édité par **[ZM40](https://zm40.com)** — catalogue de modules PrestaShop open source et pro. Atelier de développement : **[Magic Garden](https://magicgarden.fr)** (création de sites & e-commerce, hébergement infogéré, intégrations et modules PrestaShop sur mesure).

- Catalogue ZM40 : https://zm40.com
- Besoin d'une installation ou d'une personnalisation ? [Écrivez-moi](https://zm40.com/contact), c'est Nicolas qui répond.

## Licence

Distribué sous **[Open Software License 3.0](LICENSE)** : libre d'utilisation, de modification et de redistribution, **à condition de conserver la mention d'auteur, le fichier LICENSE et d'indiquer les modifications éventuelles**. Les forks et adaptations sont les bienvenus.

© 2026 Nicolas Michaud — ZM40 / Magic Garden

## Contribuer

Les *issues* et *pull requests* sont bienvenues (bugs, traductions, compatibilité). Merci de décrire votre version de PrestaShop et de PHP.

## Avertissement juridique

Ce module est une **aide à la mise en conformité** avec le droit de rétractation (art. L221-18 et suivants du Code de la consommation) et avec l'ordonnance n°2026-2. **Il ne constitue pas un conseil juridique** : le marchand reste seul responsable de la conformité de sa boutique, notamment de l'adaptation des clauses CGV et de la gestion des exceptions de l'article L221-28. Fourni « en l'état » (*as-is*), sans support inclus.
