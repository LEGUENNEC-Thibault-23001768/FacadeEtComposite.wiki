# **Wiki : Design Patterns Façade et Composite**

---

## **Façade**

### **Définition**

Le **pattern Façade** fournit une interface simplifiée pour interagir avec un ensemble complexe de sous-systèmes. Il est souvent utilisé pour réduire la complexité d'un système en masquant les détails d'implémentation et en offrant une interface unifiée.

---

### **Diagramme du Pattern Façade**

```mermaid
  graph TD;
      Client--> Facade["Facade : Fournit une interface simplifiée"];
      Facade-->Classe1DuSousSystème;
      Facade-->Classe2DuSousSystème;
      Classe1DuSousSystème-->Classe2DuSousSystème;
      Classe2DuSousSystème-->Classe3DuSousSystème;
      note1["Note : Client heureux dont le travail vient d'être facilité par la facade"]
      note2["Note : Sous-système plus complexe."]
    
      %% Positionnement des notes pour plus de clarté
      note1-.->Client ;
      note2-.->Classe3DuSousSystème;

```


### Avantages et inconvénients

:heavy_check_mark: Vous pouvez isoler votre code de la complexité du sous-système
 
:-1: Une façade peut devenir un "_God Object_"(https://fr.wikipedia.org/wiki/God_object) associée à toutes les classes de l'application.

Schéma pour illustrer le pattern Facade:


## Composite
Le pattern Composite permet de manipuler des objets individuels et des compositions d'objets de manière uniforme. Idéal pour représenter des hiérarchies d'éléments