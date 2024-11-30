# **Wiki : Design Patterns Façade et Composite**

---

## **Façade**

### **Définition**

Le **pattern Façade** fournit une interface simplifiée pour interagir avec un ensemble complexe de sous-systèmes. Il est souvent utilisé pour réduire la complexité d'un système en masquant les détails d'implémentation et en offrant une interface unifiée.

---

### **Diagramme du Pattern Façade**

```mermaid
  graph TD;
      %% Déclaration des éléments principaux
    Client-->Facade;
    Facade-->Classe1DuSousSystème;
    Facade-->Classe2DuSousSystème;
    Classe1DuSousSystème-->Classe2DuSousSystème;
    Classe2DuSousSystème-->Classe3DuSousSystème;

    %% Encadrement du sous-système
    subgraph SousSystème ["Sous-système"]
        style SousSystème stroke-dasharray: 5,5
        Classe1DuSousSystème;
        Classe2DuSousSystème;
        Classe3DuSousSystème;
    end

    %% Ajout des notes
    note1["Note : Client heureux dont le travail vient d'être facilité par la façade"];
    note2["Note : Le sous-système est plus complexe mais masqué par la façade"];
    note3["Note : Fournit une interface simplifiée"];
    note4["Note : Ce cadre représente les classes du sous-système"];

    %% Positionnement des notes
    note1-.->Client;
    note2-.->Classe3DuSousSystème;
    note3-.->Facade;
    note4-.->SousSystème;
```


### Avantages et inconvénients

:heavy_check_mark: Vous pouvez isoler votre code de la complexité du sous-système
 
:-1: Une façade peut devenir un "_God Object_"(https://fr.wikipedia.org/wiki/God_object) associée à toutes les classes de l'application.

Schéma pour illustrer le pattern Facade:


## Composite
Le pattern Composite permet de manipuler des objets individuels et des compositions d'objets de manière uniforme. Idéal pour représenter des hiérarchies d'éléments