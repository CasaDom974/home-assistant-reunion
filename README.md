# Trois alertes Home Assistant pour la maison

Un portail resté ouvert, une clim en mode froid avec la fenêtre ouverte ou une filtration oubliée ? Ces modèles créent une notification dans Home Assistant. Ils n’envoient aucune commande aux appareils.

**Version de prévisualisation 0.1** · YAML et conditions vérifiés hors ligne. Essai sur une instance Home Assistant à réaliser.

| Modèle | Condition continue | Délai initial |
|---|---|---|
| [Portail](blueprints/automation/casadom/portail.yaml) | Contact en état `on` | 5 min |
| [Climatisation](blueprints/automation/casadom/clim.yaml) | Fenêtre en état `on` et mode `cool` ou `dry` | 3 min |
| [Piscine](blueprints/automation/casadom/filtration.yaml) | Interrupteur de filtration en état `on` | 720 min |

## Premier essai avec le portail

1. Dans les outils de développement, vérifiez que le contact passe à `on` quand le portail s’ouvre. Le relais qui donne une impulsion au moteur ne fournit pas cette information.
2. Copiez le fichier YAML choisi sous `/config/blueprints/automation/casadom/`. Créez le dossier si besoin. Rechargez les automatisations. Sur un dépôt public, vous pouvez aussi importer le lien GitHub du fichier depuis la rubrique des modèles d’automatisation.
3. Créez une automatisation depuis ce modèle, choisissez le contact puis réglez le délai sur une minute. Donnez-lui un nom distinct par équipement.
4. Sur une instance de test, faites passer un contact simulé de fermé à ouvert. Consultez le panneau des notifications après une minute. Revenez au délai souhaité après les [essais](ESSAIS.md).

## Ce que l’alerte permet de conclure

Le mode froid peut rester sélectionné quand le compresseur est au repos. Une télécommande infrarouge peut aussi désynchroniser l’état affiché. Pour la piscine, l’état de l’interrupteur seul ne prouve ni le débit ni la consommation. Les 720 minutes sont un exemple configurable.

Le délai débute lorsque la condition devient vraie. Une interruption, un état inconnu ou indisponible annule le décompte. Après redémarrage ou rechargement, une condition déjà vraie peut attendre un nouveau passage de faux à vrai. Aucune durée antérieure n’est récupérée.

Une alerte persiste après retour à la normale. L’occurrence suivante remplace la précédente pour cette automatisation. Aucun push mobile n’est configuré. Ces rappels ne constituent pas un dispositif de sécurité.

## Contribuer

Ouvrez un ticket avec le modèle, la version de Home Assistant, les états avant/après et le résultat attendu. Retirez les données privées. Les exemples sont préparés par [CasaDom](https://casadom.re/?utm_source=github&utm_medium=referral&utm_campaign=blueprints), installateur et vendeur de matériel à La Réunion.

**English** · Three French-language Home Assistant blueprints for gate, AC and pool reminders. Local persistent notifications only. Preview release, pending live testing.
