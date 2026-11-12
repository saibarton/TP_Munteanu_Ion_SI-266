# Lucrarea de laborator nr. 6

Tema: GitHub, pas cu pas  
Student: Munteanu Ion  
Grupa: SI-266  
Disciplina: Tehnici de programare  
Username GitHub: saibarton  
Data: 12.11.2026

## Scopul lucrării

Exersarea comenzilor Git și păstrarea unui proiect pe GitHub.

## Depozite

- Disciplina: https://github.com/saibarton/TP_Munteanu_Ion_SI-266
- Primul exercițiu: https://github.com/saibarton/exercitiu-git
- Al doilea exercițiu: https://github.com/saibarton/exercitiu-2

Depozitul disciplinei rămâne public.

## Desfășurarea lucrării

A1. A fost folosit contul existent `saibarton`.

A2. A fost verificată versiunea Git și a fost configurată local identitatea Munteanu Ion, cu adresa GitHub noreply, ramura `main` și `pull.rebase false`.

A3. A fost creat depozitul public `exercitiu-git`, cu fișierul `README.md`.

A4. Depozitul a fost clonat cu `git clone https://github.com/saibarton/exercitiu-git.git`.

A5. A fost creat și verificat `salut.py`, care afișează `Salut, GitHub!`; comenzile `git status`, `git add` și `git commit` au fost exersate într-o ramură locală.

A6. Fișierul `salut.py` a fost încărcat pe GitHub, cu mesajul `Adaug salut.py`, prin integrarea GitHub.

A7. În README a fost adăugat rândul „Aici exersez git.”, iar modificarea a fost adusă local cu `git pull --ff-only`.

A8. A fost creat mediul virtual, apoi au fost adăugate regulile `.venv/` și `__pycache__/` în `.gitignore`; fișierele de probă au fost ignorate corect.

A9. A fost citit istoricul cu `git log --oneline`, apoi o modificare temporară în `salut.py` a fost verificată cu `git diff` și anulată cu `git restore salut.py`.

A10. Depozitul `exercitiu-2` a fost inițializat local cu `git init -b main`, iar README a fost salvat printr-un commit; fișierul a fost publicat prin integrarea GitHub, deoarece încercarea `git push -u origin main` nu s-a finalizat din lipsa autentificării în terminal.

## Rezultate

`exercitiu-git` conține `README.md`, `salut.py` și `.gitignore`. Istoricul său are patru commit-uri:

```text
ea327dc Ignor mediul virtual
ad423ba Completez README
669d85f Adaug salut.py
7ee4b72 Initial commit
```

`exercitiu-2` conține `README.md`. Ambele depozite de exercițiu sunt publice.

După anularea modificării temporare, ramura locală `main` nu conține modificări nesalvate.

## Observații

Comenzile au fost verificate într-un mediu de lucru separat. Publicarea cu `git push` dintr-un terminal autentificat rămâne de demonstrat. Invitația de colaborare pentru `cristiangonceari-dotcom` și e-mailul de predare nu au fost trimise.

## Concluzie

Git salvează versiunile unui proiect, iar GitHub păstrează copia de pe internet. Comenzile `add`, `commit`, `pull` și `push` sunt folosite pentru pregătirea, salvarea și sincronizarea modificărilor.

## Sursă

Fișa de laborator „L6_Laborator_GitHub_pas_cu_pas.docx”.
