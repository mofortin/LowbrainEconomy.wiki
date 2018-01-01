Bienvenue sur le wiki de LowbrainEconomy !!!

## Principe :
LowbrainEconomy est un plugin Spigot économique, mais il ne s'agit pas en soi d'un système d'économie. Pour fonctionner, il est prérequis d'avoir un plugin économique compatible avec Vault ou EssentialsX.

LowbrainEconomy agit comme une banque fictive permettant l'achat et la vente d'item. Par défaut, les items commencent tous avec une valeur définie initialement. Au fils du temps, la valeur des items s'ajustent selon l'offre et la demande. Ainsi, plus un item est acheté à la banque, plus sa valeur augment et plus un item est vendu à la banque, plus sa valeur diminue.

De plus, si un item n'a pas été acheté depuis longtemps, sa valeur diminuera peu à peu.

_PS : tous les éléments sont configurables._

***

## Fonctionnement :
### Administrateur :

#### Fichier de configurations :
##### [bank-data-template.yml](https://github.com/mofortin/LowbrainEconomy/blob/master/resources/bank-data-template.yml)
Il s'agit d'un template recommander pour bank-data.yml

##### [bank-data.yml](https://github.com/mofortin/LowbrainEconomy/blob/master/resources/bank-data.yml)
Ce fichier contient les données enregistrées pour chaque item. Soit, la valeur courante de l'item et la quantité restante.

##### [config.yml](https://github.com/mofortin/LowbrainEconomy/blob/master/resources/config.yml)
Ce fichier contient les configurations de la banque. Plus de détails sur chaque section sont définies directement dans le fichier

##### [default.yml](https://github.com/mofortin/LowbrainEconomy/blob/master/resources/default.yml)
Ce fichier agit de valeur par défaut si un item n'est pas configuré ou certaines configurations sont manquantes.

##### [localization.yml](https://github.com/mofortin/LowbrainEconomy/blob/master/resources/localization.yml)
Ce fichier permet de changer la langue des messages affichés par le plugin.

### Client (joueur) :

#### Commandes :
===============================================================

<> : paramètre

[] : paramètre optionnel

item : le nom officiel de l'item ou l'id ( [voir](https://minecraft-ids.grahamedgecombe.com/) )

Certain item on des variétés différentes. Par exemple, pour du Jungle Wood Plank, il faut entré plank:3.
Il est également possible d'utilisé l'id directement, soit 5:3

===============================================================
##### /lb econ sell [quantité]
Un joueur peu seulement vendre l'item qui a en main. Si aucune quantité n'est spécifiée, la totalité du stack est pris. A la commande, l'item sera enlevé de l'inventaire du joueur. Il lui sera maintenant possible de confirmer ou canceler la transaction dans les 20 secondes qui suivent. Si la transaction n'est pas confirmer, celle-ci sera canceler et les items lui seront retourner. Si la transaction est confirmer, il recevra le montant d'argent lui étant dû.

##### /lb econ buy <<item>item> <quantité>
Pour effectuer un achat, il suffit d'entré la commande avec l'item et la quantité désirer. Une fois effectuer, il lui sera possible de confirmer ou canceler la transaction dans les 20 secondes. Comme pour la vente, si la transaction n'est pas confirmer, elle est automatiquement canceler et aucun montant n'est pris du compte du joueur.

##### /lb econ confirm
Commande pour confirmer une transaction

##### /lb econ cancel
Commande pour canceler une transaction

##### /lb econ worth [item]
Commande pour savoir la valeur d'un item ainsi que la quantité restante en banque. Si aucun item n'est spécifié, l'item en main sera pris.

##### /lb econ pricey [max]
Liste les items les plus chères. Le dernier argument spécifie la limite de la list, par défaut 10.

##### /lb econ cheapest [max]
Liste les items les moins chères. Le dernier argument spécifie la limite de la list, par défaut 10.
