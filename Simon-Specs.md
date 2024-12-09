[Lien vers le code des specs](https://github.com/Yolino/2TL2-3/blob/main/Specs_simon.py)

# Client

## __init__(self, nom: str, prenom: str, numeroTelephone: int)
* **PRE** :  
   - `nom` et `prenom` sont des chaînes de caractères.  
   - `numeroTelephone` est un entier représentant le numéro de téléphone du client.  
* **POST** :  
   - Crée un objet `Client` avec les attributs `nom`, `prenom`, et `numeroTelephone`.  
   - L'objet client peut être utilisé pour créer, modifier ou supprimer des réservations.  

---

## creerReserv(self, reservation: dict)
* **PRE** :  
   - `reservation` est un dictionnaire contenant des informations sur la réservation (date, heure, nombre de personnes, etc.).  
* **POST** :  
   - Associe la réservation fournie à ce client.  
   - Retourne un lien entre le client et sa réservation.  
* **RAISES** :  
   - `TypeError` si `reservation` n'est pas un dictionnaire.  
   - `ValueError` si les données de la réservation sont invalides.  

---

## supprimerReserv(self)  
* **PRE** :  
   - Aucune précondition spécifique.  
* **POST** :  
   - Supprime la réservation associée à ce client.  
   - Si aucune réservation n'est associée, aucun effet.  
* **RAISES** :  
   - Aucun.  

---

## modifierReserv(self, nouvelle_reservation: dict)
* **PRE** :  
   - `nouvelle_reservation` est un dictionnaire contenant les nouvelles informations de la réservation.  
* **POST** :  
   - Met à jour les informations de la réservation associée au client.  
   - Si aucune réservation n'est associée, une nouvelle réservation est créée.  
* **RAISES** :  
   - `TypeError` si `nouvelle_reservation` n'est pas un dictionnaire.  
   - `ValueError` si les données de la nouvelle réservation sont invalides.  

---

# Reservation

## __init__(self, date: date, nbrePersonne: int, heure: int, statut: str)  
* **PRE** :  
   - `date` est un objet de type `date`.  
   - `nbrePersonne` est un entier représentant le nombre de personnes.  
   - `heure` est un entier représentant l'heure de la réservation (format 24h).  
   - `statut` est une chaîne indiquant l'état de la réservation (ex : "confirmée", "annulée").  
* **POST** :  
   - Crée un objet `Reservation` avec les attributs fournis.  
   - Permet de gérer la confirmation, l'annulation ou la modification de la réservation.  

---

## confirmer(self)  
* **PRE** :  
   - La réservation existe et son statut peut être modifié.  
* **POST** :  
   - Met à jour le statut de la réservation à `"confirmée"`.  
* **RAISES** :  
   - Aucun.  

---

## annuler(self)  
* **PRE** :  
   - La réservation existe et son statut peut être modifié.  
* **POST** :  
   - Met à jour le statut de la réservation à `"annulée"`.  
* **RAISES** :  
   - Aucun.  

---

## modifier(self, date: date = None, nbrePersonne: int = None, heure: int = None, statut: str = None)  
* **PRE** :  
   - `date` est un objet de type `date`.  
   - `nbrePersonne` est un entier représentant le nombre de personnes.  
   - `heure` est un entier représentant l'heure de la réservation.  
   - `statut` est une chaîne indiquant le nouveau statut de la réservation.  
* **POST** :  
   - Met à jour les informations de la réservation en fonction des paramètres fournis.  
* **RAISES** :  
   - `TypeError` si un paramètre est d'un type incorrect.  
   - `ValueError` si les nouvelles données sont invalides.  
