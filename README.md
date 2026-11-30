# Tehnici de programare

- Nume și prenume: Munteanu Ion
- Grupa: SI-266
- Universitatea Tehnică a Moldovei
- Facultatea Calculatoare, Informatică și Microelectronică

Depozit pentru lucrările de laborator la disciplina Tehnici de programare și pentru atestare.

## Lucrări încărcate

- Laboratorul 1 — raport pwn.college.
- Laboratorul 2 — raport.
- Laboratorul 3 — program Python.
- Laboratorul 4 — arhivă cu lucrarea.
- Laboratorul 5 — [decoder, forensics și steganografie](Laborator_5); [raport](Laborator_5/raport.md), probe și rezultate.
- Laboratorul 6 — [GitHub, pas cu pas](Laborator_6_GitHub/L6_TP_Munteanu_Ion_SI-266.md); [exercitiu-git](https://github.com/saibarton/exercitiu-git) și [exercitiu-2](https://github.com/saibarton/exercitiu-2).
- Laboratorul 7 — [colecții și compararea capturilor Linux](Laborator_7).
- Laboratorul 8 — [funcții, excepții și analiza auth.log](Laborator_8).
- Laboratorul 9 — [obiecte și clase: procese și evenimente Windows](Laborator_9).
- Laboratorul 10 — [with și pytest: amprente de fișiere, forensics și teste](Laborator_10); [program Python](L10_TP_Munteanu_Ion_SI-266.py).
- Atestarea 1 — `Examen/1/Munteanu_Ion/main.py` și `checker.py`.

## Rularea atestării

Este necesar Python 3 și biblioteca requests:

```sh
python -m pip install requests
cd Examen/1/Munteanu_Ion
python main.py
```

## Rularea laboratoarelor 7–9

Programele interactive se pornesc din terminal:

```sh
python L7_TP_Munteanu_Ion_SI-266.py
python L8_TP_Munteanu_Ion_SI-266.py
python L9_TP_Munteanu_Ion_SI-266.py
```

Se rulează câte o comandă, în funcție de lucrarea aleasă. Opțiunea `p` pregătește folderul de predare. Folderele `Laborator_7`, `Laborator_8` și `Laborator_9` sunt deja generate și conțin codul, capturile de laborator și testele din șabloane.

## Rularea laboratorului 10

```sh
python L10_TP_Munteanu_Ion_SI-266.py
```

Pentru teste, instalează `pytest` și rulează din folderul `Laborator_10`:

```sh
python -m pip install pytest
python -m pytest -q arsenal/forensics/test_amprente.py
cd reparare
python -m pytest -q
```
