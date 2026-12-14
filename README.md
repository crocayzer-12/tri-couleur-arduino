# Detect and sort : 
Système de tri automatique par détection de couleur, basé sur Arduino Nano.

# Statut du projet : 
En cours

# Objectif / Finalité : 
Une petite machine qui trie des objets toute seule selon leur couleur. Un objet arrive sur un tapis, la machine le détecte, regarde sa couleur, puis le dirige vers le bac A (rouge) ou le bac B (autres).

*Inspiré du système du tri de déchets*

# Fonctionnement : 
1. Percevoir : un capteur infrarouge détecte l'objet, puis un capteur de couleur l'identifie.
2. Décider : l'Arduino compare les valeurs mesurées et choisit le bac.
3. Agir : le moteur arrête le tapis, puis un servomoteur oriente la trappe vers le bon bac.

*Le système est dit intelligent parce qu'il prend lui-même une décision à partir de mesures, sans intervention humaine.*

# Composants utilisés (modèles précis inclus) :

| Composant | Modèle | Rôle |
|---|---|---|
| Microcontrôleur | Arduino Nano V3 | Cerveau du système |
| Capteur de présence | FC-51 (infrarouge) | Détecte l'objet |
| Capteur de couleur | GY-31 (TCS3200) | Identifie la couleur |
| Servomoteur | SG90 | Oriente la trappe |
| Moteur | TT à réducteur métal 90:1 | Entraîne le tapis |
| Driver moteur | L298N | Commande le moteur |
| Alimentation | 4 piles AA | Alimente moteur et servo |

# Partie mécanique : 
Châssis en contreplaqué, tapis entraîné par une roue de 65 mm et un rouleau en tube PVC

# Critère de réussite : 
Au moins 90 % de tris corrects sur 50 essais

# Avancement : 

- [x] Choix des composants et commande du matériel
- [ ] Programme de base écrit
- [ ] Construction du châssis et du tapis
- [ ] Câblage et tests des composants
- [ ] Mesures et résultats

