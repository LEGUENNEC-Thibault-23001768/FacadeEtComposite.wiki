# **Wiki : Design Patterns Façade et Composite**

---

## **Façade**

### **Définition**

Le **pattern Façade** fournit une interface simplifiée pour interagir avec un ensemble complexe de sous-systèmes. Il est souvent utilisé pour réduire la complexité d'un système en masquant les détails d'implémentation et en offrant une interface unifiée.

---

### **Diagramme du Pattern Façade**

```mermaid
  graph TD;

    Client-->Facade;
    Facade-->Classe1DuSousSystème;
    Facade-->Classe2DuSousSystème;
    Classe1DuSousSystème-->Classe2DuSousSystème;
    Classe2DuSousSystème-->Classe3DuSousSystème;

    subgraph '
        style ' stroke-dasharray: 5,5
        Classe1DuSousSystème;
        Classe2DuSousSystème;
        Classe3DuSousSystème;
    end

    note1["Client heureux dont le travail vient d'être facilité par la façade"];
    note2["Sous-système plus complexe"];
    note3["Fournit une interface simplifiée"];

    note1-.->Client;
    note3-.->Facade;
    note2-.->Classe2DuSousSystème;
```


### Avantages et inconvénients

:heavy_check_mark: Vous pouvez isoler votre code de la complexité du sous-système
 
:-1: Une façade peut devenir un "_God Object_"(https://fr.wikipedia.org/wiki/God_object) associée à toutes les classes de l'application.



## Composite
Le pattern Composite permet de manipuler des objets individuels et des compositions d'objets de manière uniforme. Idéal pour représenter des hiérarchies d'éléments

```mermaid
   graph TD;

    %% Couleurs pour chaque type d'élément
    style Component fill:#f9f9f9,stroke:#333,stroke-width:2
    style Leaf fill:#c8e6c9,stroke:#4caf50,stroke-width:2
    style Composite fill:#ffccbc,stroke:#ff5722,stroke-width:2

    %% Déclaration des éléments
    Component["<<Component>>\n- Operation()"]:::Component
    Composite1["<<Composite>>\n- Add(Component)\n- Remove(Component)\n- GetChild()"]:::Composite
    Composite2["<<Composite>>"]:::Composite
    Leaf1["<<Leaf>>\n- Operation()"]:::Leaf
    Leaf2["<<Leaf>>"]:::Leaf

    %% Relations
    Component --> Composite1
    Composite1 --> Leaf1
    Composite1 --> Leaf2
    Composite1 --> Composite2
    Composite2 --> Leaf2 
```
