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
    Facade-->SousSysteme1;
    Facade-->SousSysteme2;
    SousSysteme2-->SousSysteme3;

### Avantages et inconvénients

:heavy_check_mark: Vous pouvez isoler votre code de la complexité du sous-système
 
:-1: Une façade peut devenir un "_God Object_"(https://fr.wikipedia.org/wiki/God_object) associée à toutes les classes de l'application.

Schéma pour illustrer le pattern Facade:

```mermaid
graph TD;
    Client-->Facade;
    Facade-->ClasseDuSousSystème;
    ClasseDuSousSystème-->ClasseDuSousSystème1;
    ClasseDuSousSystème-->ClasseDuSousSystème2;
    ClasseDuSousSystème2-->ClasseDuSousSystème3;
```


## Composite
Le pattern Composite permet de manipuler des objets individuels et des compositions d'objets de manière uniforme. Idéal pour représenter des hiérarchies d'éléments