# Anàlisi de l'impacte de les onades de calor en la mobilitat de Barcelona

Aquest repositori conté el codi font en **R** utilitzat per al desenvolupament de la memòria del Treball de Final de Grau en Estadística Aplicada (Universitat Autònoma de Barcelona, curs 2025-2026).

L'objectiu de l'estudi és avaluar l'impacte de l'estrès tèrmic agut sobre els patrons de mobilitat diària a la ciutat de Barcelona durant els estius del trienni 2022-2024, aplicant un disseny estadístic de cas-control aparellat.

## Estructura del Repositori

El codi s'ha dividit en dos blocs metodològics ben diferenciats per facilitar-ne la reproductibilitat:

* **`Neteja i creació de les dades.Rmd`**: Script encarregat de la ingesta de dades brutes, filtratge de control de qualitat geogràfic (província de Barcelona) i temporal (juny, juliol, agost de 2022-2024). Inclou l'algorisme estadístic de fusió (*merge*) entre la base meteorològica del projecte *Vulnera* i la definició de les 6 onades de calor homogenies analitzades.
* **`Anàlisi.Rmd`**: Codi font destinat al càlcul de l'estadística descriptiva agregada, execució de contrastos d'hipòtesis, càlcul de coeficients de correlació no paramètrica de Spearman ($r$) i l'ajust dels models de regressió lineal multivariant (per a la mobilitat global i la població vulnerable de gent gran). També inclou les rutines del diagnòstic de residus (homocedasticitat i test de normalitat de Shapiro-Wilk).

## Requisits del Programari

Per poder executar els fitxers de descompte Markdown (`.Rmd`), necessitaràs un entorn R actiu (versió $\ge$ 4.3.3 recomanada) amb els següents paquets de codi instal·lats:

```R
install.packages(c("tidyverse", "lubridate", "zoo", "dplyr", "writexl"))
# El projecte utilitza el paquet especialitzat en Big Data de transport:
install.packages("spanishoddata")
```
