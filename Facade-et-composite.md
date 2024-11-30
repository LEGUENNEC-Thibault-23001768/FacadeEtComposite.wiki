# **Wiki : Design Patterns Façade et Composite**

---

## **Façade**

### **Définition**

Le **pattern Façade** fournit une interface simplifiée pour interagir avec un ensemble complexe de sous-systèmes. Il est souvent utilisé pour réduire la complexité d'un système en masquant les détails d'implémentation et en offrant une interface unifiée.

---

### **Diagramme du Pattern Façade**

```mermaid
%% ### **Diagramme du Pattern Façade**
%% Ce diagramme illustre le pattern de conception Façade,
%% où un client interagit avec une façade simplifiée
%% qui orchestre les interactions avec les sous-systèmes.
  graph TD;
      %% Le client utilise la façade
      Client-->Facade;
      Facade-->ClasseDuSousSystème1;
      Facade-->ClasseDuSousSystème2;
      ClasseDuSousSystème1-->ClasseDuSousSystème2;
      ClasseDuSousSystème2-->ClasseDuSousSystème3;
```


### Avantages et inconvénients

:heavy_check_mark: Vous pouvez isoler votre code de la complexité du sous-système
 
:-1: Une façade peut devenir un "_God Object_"(https://fr.wikipedia.org/wiki/God_object) associée à toutes les classes de l'application.

Schéma pour illustrer le pattern Facade:


## Composite
Le pattern Composite permet de manipuler des objets individuels et des compositions d'objets de manière uniforme. Idéal pour représenter des hiérarchies d'éléments