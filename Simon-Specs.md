[Lien vers le code des specs](https://github.com/Yolino/2TL2-3/blob/main/Specs_simon.py)

# Client

## \_\_init_\_\(self, lname:str, fname:str, phone_number:str)

* PRE : lname, fname, phone_number sont des chaines de caractères.
* POST : l'objet Client possède un numéro d'identification et sera un dictionnaire vide contenant les informations personnelles (nom, prénom, numéro de télephone)

## create_client(client: dict[str])

* PRE : client est un dictionnaire dont les clés sont : "idclient", "lname", "fname", "phone_number" toutes correspondant à une chaine de caractère.
* POST : Si le client n'existe pas, la fonction create_client() est initialisée à vide. S'il manque une information, elle sera laissée à vide. Retourne client.
* RAISES : Error si le client existe déjà / TypeError si client, n'est pas un dictionnaire ou ne correspond pas.

## remove_client(client: dict[str])

* PRE : client est un dictionnaire dont les clés sont : "idclient", "lname", "fname", "phone_number" toutes correspondant à une chaine de caractère.
* POST : Permet la suppression du client
* RAISES : Error si le client n'existe pas, mais ne l'initialise pas.

## modify_reserv(client: dict[str])
* PRE : client est un dictionnaire dont les clés sont : "idclient", "lname", "fname", "phone_number" toutes correspondant à une chaine de caractère.
* POST : Retourne la modification du client, comme l'ajout d'un numéro de téléphone. Si le client n'existe pas, la fonction create_client() est alors appelé et les informations fournies permettront la création d'un client.
* RAISES : Si le client n'existe pas, TypeError. Si la modification est un entier ERROR.



# Reservation 

## \_\_init_\_\(self, date: date, nbrepeople: int, hours: int, statut: bool, client: dict[str]):
* PRE : date est au format date, nbrePeople et hours sont des entiers, statut un booléen et client le dictionnaire d'information du client
* POST : L'objet réservation, possède un numéro d'identification et sera un dictionnaire vide qui contiendra les informations suivantes : date de réservation, nombre de personnes présentent, l'heure de réservation, statut de la table (libre ou non) et les informations du client.

## confirm(self, table: Tables.number_table: int):

* PRE : réservation est un dictionnaire vide dont les clés sont : idtable, date, nbrepeople, hours, statut, table et les informations du client sous format de dictionnaire.
* POST : Retourne la table complète avec les informations du client et celles supplémentaire. Si la table n'est pas créée, la fonction create_table dans la classe Table est appelée afin de créer une table et poursuivre la réservation.
* RAISES : TypeError si la table n'existe pas, elle est d'abord créée puis les informations sont ajoutées. ERROR, si le client n'existe pas, la fonction create_client() est joué pour créer le client et confirmer la réservation. 

## cancel(self, table: Tables.number_table: int):

* PRE : réservation est un dictionnaire vide dont les clés sont : idtable, date, nbrepeople, hours, statut, table et les informations du client sous format de dictionnaire.
* POST : Permet la suppression de la réservation à la table en fonction de son id.
* RAISES : TypeError si la table ou le client n'existe pas. 

## modify(self, table: Tables.number_table: int):

* PRE : réservation est un dictionnaire vide dont les clés sont : idtable, date, nbrepeople, hours, statut, table et les informations du client sous format de dictionnaire.
* POST : Permet la modification de données de la table grâce à son id. Et ensuite met à jour dans le fichier JSON avec les informations changées.
* RAISES : TypeError mauvais format de données (EX : un str pour l'heure), table ou client non-existant.