<br><br>
_**Ce document a été réalisé avec GPT4 pour la clarification et l'amélioration des idées.**_
<br>
[Specs_Robin.py](https://github.com/Yolino/2TL2-3/blob/main/Specs_Robin.py)
# Restaurant
__init__(self, name: str, number_place: int)
* PRE : name est une chaîne de caractères et number_place est un entier positif.
* POST : L'objet Restaurant est créé avec un nom, un nombre de places, et une liste vide pour les commandes.
* RAISES : TypeError si name n'est pas une chaîne de caractères ou number_place n'est pas un entier positif.

## change_table_location(self, table_id: int, new_x: int, new_y: int) -> str
* PRE : table_id, new_x, et new_y sont des entiers.
* POST : Met à jour l'emplacement de la table spécifiée et retourne une confirmation.
* RAISES : ValueError si la table n'existe pas, TypeError si table_id, new_x, ou new_y ne sont pas des entiers.

## manage_password(self, old_password: str, new_password: str, confirm_new_password: str) -> str
* PRE : old_password, new_password, et confirm_new_password sont des chaînes de caractères.
* POST : Met à jour le mot de passe si les conditions sont remplies et retourne un message de confirmation.
* RAISES : ValueError si le mot de passe actuel est incorrect ou si les nouveaux mots de passe ne correspondent pas, TypeError si les mots de passe ne sont pas des chaînes de caractères.

# Serveur
## __init__(self, name: str)
* PRE : name est une chaîne de caractères.
* POST : L'objet Serveur est créé avec un nom.
* RAISES : TypeError si name n'est pas une chaîne de caractères.

## take_command(self, order)
* PRE : order est une instance de la classe Commande.
* POST : La commande est ajoutée au système de commandes.
* RAISES : TypeError si order n'est pas une instance de Commande, ValueError si la commande existe déjà dans le système.

## delete_command(self, order_id: int)
* PRE : order_id est un entier représentant l'identifiant de la commande.
* POST : La commande correspondante est supprimée du système de commandes.
* RAISES : ValueError si la commande n'existe pas dans le système, TypeError si order_id n'est pas un entier.