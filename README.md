# Planificador de Visionat de Continguts (PDDL)

Aquest repositori conté la implementació d’un planificador automàtic per gestionar el visionat de continguts audiovisuals (sèries i pel·lícules) utilitzant PDDL. El projecte desenvolupa progressivament quatre extensions del domini, incorporant restriccions creixents i experimentació sobre el rendiment dels planificadors.

---

## Objectiu

L’objectiu principal és crear un planificador capaç de generar plans de visionat correctes i eficients tenint en compte restriccions de dependències, paral·lelisme, límits de continguts per dia i duracions màximes.

---

## Contingut del repositori

### 1. **Dominis PDDL**

Inclou els dominis:

* **Extensió bàsica**: predecessors simples.
* **Extensió 1**: múltiples predecessors per contingut.
* **Extensió 2**: predecessors i continguts paral·lels.
* **Extensió 3**: màxim de 3 continguts per dia.
* **Extensió 4**: límit de 200 minuts diaris i gestió de duracions.

Cada domini defineix predicats, accions i restriccions pròpies de cada nivell de complexitat.

### 2. **Problemes PDDL**

Conjunts de jocs de proves, tant manuals com generats automàticament, amb:

* Relacions de predecessors,
* Grups de continguts paral·lels,
* Duracions individuals,
* Estats inicials i objectius complets.

### 3. **Generadors automàtics (Python)**

Eines que creen problemes PDDL de mida gran per provar l’escalabilitat del planificador:

* Generador per a l’extensió 3
* Generadors per a l’extensió 4 (predecessors, paral·leles i mixtos)

Els generadors controlen restriccions com:

* Mida dels grups de paral·leles,
* Proporció de predecessors,
* Límits de temps totals.

### 4. **Experimentació**

S’inclouen estudis de rendiment sobre:

* Creixement del temps de planificació segons el nombre de continguts,
* Impacte de la proporció de predecessors,
* Influència dels grups paral·lels,
* Comparació entre extensions,
* Escalabilitat fins a 200 continguts.

Les conclusions mostren que les restriccions temporals (Extensió 4) milloren el comportament i redueixen significativament temps d’execució respecte extensions anteriors.

---

## Estructura del projecte

```
/dominis/          # Fitxers PDDL dels dominis
/problemes/        # Jocs de proves PDDL
/generadors/       # Scripts Python per crear problemes
/experimentacio/   # Resultats i gràfics d’experiments
README.md
```

---

## Planificadors utilitzats

S’han emprat principalment:

* **Fast Downward**
* **Metric Fast Forward**

Executats sobre els dominis i problemes generats per validar el funcionament i analitzar el rendiment.

---

## Conclusions

El projecte mostra com el model PDDL pot escalar progressivament, integrant noves restriccions sense perdre consistència.
L’Extensió 4 resulta la més robusta i ràpida gràcies a la gestió del temps i al control de continguts paral·lels, mentre que l’Extensió 3 pateix més limitacions amb grups grans.
La combinació de modelatge formal, planificadors heurístics i experimentació permet analitzar de manera rigorosa el comportament del sistema.

---

## Autores

Nadia Fernandez, Jana Roman, Júlia Pedrol i Paula Justo
Universitat Politècnica de Catalunya – FIB
