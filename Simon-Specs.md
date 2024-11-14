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

## modify_reserv(client: dict)
* PRE : client est un dictionnaire dont les clés sont : "idclient", "lname", "fname", "phone_number" toutes correspondant à une chaine de caractère.
* POST : Retourne la modification du client, comme l'ajout d'un numéro de téléphone. Si le client n'existe pas, la fonction create_client() est alors appelé et les informations fournies permettront la création d'un client.
* RAISES : Si le client n'existe pas, TypeError. Si la modification est un entier ERROR.