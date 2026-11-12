# Laboratorul 6. GitHub, pas cu pas

**Nume și prenume:** Munteanu Ion  
**Grupa:** SI-266  
**Disciplina:** Tehnici de programare  
**Username GitHub:** saibarton  
**Data:** 12.11.2026

## Scopul lucrării

Exersarea comenzilor Git de bază și folosirea GitHub pentru păstrarea fișierelor și a istoricului unui proiect.

## Linkuri

- Depozitul disciplinei: https://github.com/saibarton/TP_Munteanu_Ion_SI-266
- Primul depozit public: https://github.com/saibarton/exercitiu-git
- Al doilea depozit public: https://github.com/saibarton/exercitiu-2

Depozitul disciplinei a fost redenumit în formatul cerut și este păstrat public la cererea titularului.

## Pașii A1–A10

**A1. Contul GitHub.** Am folosit contul existent `saibarton` pentru cele două depozite de exercițiu.

**A2. Configurarea Git.** În mediul de lucru am verificat Git 2.52.0 și am configurat identitatea locală `Munteanu Ion`, adresa GitHub noreply, ramura `main` și `pull.rebase false`.

**A3. Primul depozit.** Am creat pe GitHub depozitul public `exercitiu-git`, cu un fișier `README.md` și commit-ul inițial.

**A4. Clonarea.** Am folosit `git clone https://github.com/saibarton/exercitiu-git.git` pentru a aduce proiectul în mediul de lucru.

**A5. Status, add și commit.** Am verificat că `salut.py` afișează `Salut, GitHub!` și am exersat `git status`, `git add salut.py` și `git commit -m "Adaug salut.py"` într-o ramură locală de exercițiu.

**A6. Publicarea.** Fișierul `salut.py` a fost publicat pe GitHub prin conexiunea integrată, cu mesajul `Adaug salut.py`; publicarea prin comanda `git push` din terminal nu a fost realizată.

**A7. Aducerea schimbărilor.** Am adăugat în README propoziția „Aici exersez git.” și am verificat că `git pull --ff-only` aduce modificarea local prin fast-forward.

**A8. Fișierul .gitignore.** Am creat mediul virtual `.venv`, am publicat regulile `.venv/` și `__pycache__/` și am verificat cu `git check-ignore` că fișierele de probă sunt ignorate.

**A9. Istoria și diferențele.** Am citit cele patru commit-uri cu `git log --oneline`, am adăugat temporar `print("al doilea")`, am văzut rândul nou cu `git diff` și l-am anulat cu `git restore salut.py`.

**A10. Al doilea depozit.** Am inițializat local `exercitiu-2` prin `git init -b main` și am salvat `README.md` prin `git add` și `git commit`, iar conținutul a fost publicat în depozitul public prin conexiunea GitHub; încercarea `git push -u origin main` din terminal a eșuat din lipsa autentificării.

## Verificarea rezultatului

| Depozit | Fișiere publicate | Istoric |
| --- | --- | --- |
| exercitiu-git | README.md, salut.py, .gitignore | 4 commit-uri |
| exercitiu-2 | README.md | 1 commit |

Istoricul public al primului depozit:

```text
ea327dc Ignor mediul virtual
ad423ba Completez README
669d85f Adaug salut.py
7ee4b72 Initial commit
```

Conținutul fișierului `salut.py`:

```python
print("Salut, GitHub!")
```

Rezultatul rulării:

```text
Salut, GitHub!
```

Conținutul fișierului `.gitignore`:

```gitignore
.venv/
__pycache__/
```

După `git restore`, copia locală a ramurii `main` nu conține modificări nesalvate.

## Ce rămâne de realizat pentru predarea completă

Publicarea din terminal prin `git push -u origin main` trebuie demonstrată dintr-un mediu autentificat. Încărcarea prin conexiunea GitHub nu înlocuiește această cerință a pasului A10.

Depozitul disciplinei rămâne public conform opțiunii titularului, deși fișa solicită un depozit privat. Invitația pentru `cristiangonceari-dotcom` și e-mailul de predare la `cristian.gonceari@isa.utm.md` nu au fost trimise.

## Concluzie

Git păstrează istoricul proiectului, iar GitHub permite publicarea lui pe internet. `add` pregătește fișierele, `commit` salvează o versiune, `pull` aduce schimbările, iar `push` trimite commit-urile locale pe server. Fișierul `.gitignore` exclude fișierele care nu trebuie urmărite.

## Surse și ajutor

Fișa de laborator „L6_Laborator_GitHub_pas_cu_pas.docx”. ChatGPT a ajutat la pregătirea fișierelor, executarea comenzilor într-un mediu de lucru separat, publicarea pe GitHub și redactarea raportului. Comenzile locale nu au fost executate pe calculatorul personal al studentului. Istoricul public creat prin conexiunea GitHub și commit-urile locale de exercițiu sunt distincte.
