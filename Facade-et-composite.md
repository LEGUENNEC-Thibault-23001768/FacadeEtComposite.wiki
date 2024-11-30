# **Wiki : Design Patterns Façade et Composite**

---

## **Façade**

### **Définition**

Le **pattern Façade** fournit une interface simplifiée pour interagir avec un ensemble complexe de sous-systèmes. Il est souvent utilisé pour réduire la complexité d'un système en masquant les détails d'implémentation et en offrant une interface unifiée.

---

### **Diagramme du Pattern Façade**

```mermaid
  graph TD;

    style Client fill:#80DEEA,stroke:#00796B,stroke-width:2
    style Facade fill:#FFEB3B,stroke:#F57F17,stroke-width:2
    style Classe1DuSousSystème fill:#C8E6C9,stroke:#388E3C,stroke-width:2
    style Classe2DuSousSystème fill:#A5D6A7,stroke:#388E3C,stroke-width:2
    style Classe3DuSousSystème fill:#81C784,stroke:#388E3C,stroke-width:2

    Client-->Facade;
    Facade-->Classe1DuSousSystème;
    Facade-->Classe2DuSousSystème;
    Classe1DuSousSystème-->Classe2DuSousSystème;
    Classe2DuSousSystème-->Classe3DuSousSystème;

    subgraph '
        style ' stroke-dasharray: 5,5,stroke:#388E3C,stroke-width:2
        Classe1DuSousSystème;
        Classe2DuSousSystème;
        Classe3DuSousSystème;
    end

    %% Notes explicatives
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
Le **pattern Composite** permet de manipuler des objets individuels et des compositions d'objets de manière uniforme. Idéal pour représenter des hiérarchies d'éléments.

```mermaid
   graph TD;

    Objet["Objet"]:::ObjetStyle
    Composite1["Composite(Groupe d'objets)"]:::CompositeStyle
    Composite2["Composite(Sous-groupe)"]:::CompositeStyle
    Feuille1["Feuille"]:::FeuilleStyle
    Feuille2["Feuille"]:::FeuilleStyle
    Feuille3["Feuille"]:::FeuilleStyle

    Objet --> Composite1
    Composite1 --> Feuille1
    Composite1 --> Feuille2
    Composite1 --> Composite2
    Composite2 --> Feuille3

    classDef ObjetStyle fill:#87CEEB,stroke:#1E90FF,stroke-width:2; 
    classDef CompositeStyle fill:#FFD700,stroke:#FFA500,stroke-width:2; 
    classDef FeuilleStyle fill:#98FB98,stroke:#32CD32,stroke-width:2; 

```

### Avantages et inconvénients

:heavy_check_mark: Avantages

Permet de traiter de manière uniforme les objets individuels et les compositions d'objets. Cela simplifie    l'interface pour les clients qui interagissent avec les objets du système.

:-1: Inconvénients

Peut entraîner une surcharge si la hiérarchie d'objets devient trop complexe, ce qui peut rendre le système difficile à comprendre.

<br>

### **Comparaison des deux Pattern**

<br>

| Critère               | **Façade**                               | **Composite**                           |
|-----------------------|------------------------------------------|-----------------------------------------|
| **Objectif principal** | Simplification de l’interface utilisateur | Manipulation uniforme des objets simples et composites |
| **Utilisation typique**| Interfaces simplifiées pour des sous-systèmes complexes | Structures hiérarchiques d’objets |
| **Avantages**          | Masquage de la complexité                | Traitement uniforme des objets simples et composites |
| **Inconvénients**      | Peut devenir un "God Object"            | Surcharge de complexité pour des hiérarchies trop profondes |

