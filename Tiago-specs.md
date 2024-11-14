[Lien du code avec les specs](https://github.com/Yolino/2TL2-3/blob/main/specs_tiago.py)
# Table ()

## \_\_init\_\_(self, number_table : int, number_places : int)
* PRE : number_table est le numéro qui identifie la table (c'est un nombre entier), 
        number_places est le nombre de places disponibles à la table (c'est un nombre entier)

* POST : initialise le numéro d'identification d'une table ainsi que le nombre de places qui lui est rattaché

## create_table(self)
* PRE : la méthode va chercher les informations comme le numéro qui identifie la table ainsi que le nombre de places disponibles à la table 
        qui est disponible dans sa classe

* POST : retourne la table qui sera enregistrer dans la base de données (JSON ou SQLITE) associé aux tables

* RAISES  : ValueError si la table existe déjà

## delete_table(self)
* PRE : la méthode va chercher les informations comme le numéro qui identifie la table qui est disponible dans sa classe

* POST : suprime la table de la base de données (JSON ou SQLITE) associé aux tables

* RAISES  : ValueError si la table n'existe pas

## is_available(self)
* PRE : la méthode va chercher les informations comme le numéro qui identifie la table qui est disponible dans sa classe

* POST : retourne 'True' ou 'False' si la table est disponible ou non 

* RAISES  : ValueError si la table n'existe pas

# Order ()

## \_\_init\_\_(self, number_order : int, status: str)
* PRE : number_order est le numéro de la commande (c'est un nombre entier), 
       status est présent pour montrer si une commande a été prise ou non et si elle est en train d'être créé (c'est une chaine de caractère)

* POST : initialise le numéro de la commande et son status

## add_plat(self, plat = Plat.name_plat : str)

* PRE : la méthode va chercher les informations comme le numéro de la commande qui est initialisé dans cette classe et ainsi que le nom du plat 
       (c'est une chaine de caractère) dans la base de donnée des plats.

* POST : ajoute le plat dans la base de données (JSON ou SQLITE) associé aux commandes 

* RAISES : ValueError si le plat n'existe pas dans la classe Plats

## delete_plat(self ,plat = Plat.name_plat : str)

* PRE : la méthode va chercher les informations comme le numéro de la commande qui est initialisé dans cette classe et ainsi que le nom du plat 
       (c'est une chaine de caractère) dans la base de donnée des plats.

* POST : supprime le plat dans la base de données (JSON ou SQLITE) associé aux commandes 

* RAISES : ValueError si le plat n'existe pas dans la commande

## modify_plat(self, plat = Plat.name_plat : str)

* PRE : la méthode va chercher les informations comme le numéro de la commande qui est initialisé dans cette classe et ainsi que le nom du plat 
       (c'est une chaine de caractère) dans la base de donnée des plats.

* POST : modifie le plat en fonction des préférences du client (allergènes ?) dans la base de données (JSON ou SQLITE) associé aux commandes

* RAISES : ValueError si le plat n'existe pas dans la commande