# FET cu interfață nouă (versiune neoficială)

**Română** · [English](README-EN.md)

Versiune modificată a programului liber de făcut orare **FET 7.14.2**, pentru Linux Mint 22, Windows 10/11 (64 de biți) și macOS 12 sau mai nou.
**Nu este versiunea oficială** și nu este făcută sau susținută de autorii FET. Programul oficial se găsește la <https://lalescu.ro/liviu/fet/>.

> Versiune de test. Lucrați pe copii ale fișierelor `.fet`.

## Ce are în plus
- fereastră principală cu butoane mari și orarul întregii școli
- mutarea orelor cu mouse-ul, cu lista suprapunerilor
- asistent pas cu pas la prima utilizare
- introducerea rapidă a datelor, modificarea lor în același tabel, copierea la clasele paralele și verificarea lor
- câți profesori pot veni la fiecare oră, față de câte clase au nevoie
- limite puse deodată unui grup de profesori
- pagină în care profesorii aleg pe telefon când pot veni, iar programul le citește răspunsurile
- pagină cu încadrarea, pe care o completează altcineva; se încarcă numai diferențele
- preferințe ale profesorilor, respectate dacă se poate
- norma profesorilor, comparată cu orele primite
- generare mai rapidă și mai multe căutări în paralel
- repararea și îmbunătățirea unui orar existent
- când orarul nu se poate face: mai multe alternative, în care se schimbă doar câteva condiții ale profesorilor
- diagnosticul orarului, cu semn la rândurile care au o soluție; schimbări recomandate și mai multe variante comparate
- „Ce se întâmplă dacă…?”: ce ar însemna pentru ceilalți cererea unui profesor
- mai puține ferestre la toți profesorii sau numai la unul; tabel care arată dacă orarul este echitabil
- „De ce nu se poate?”: găsește condițiile care se contrazic
- găsirea și corectarea orelor blocate care fac orarul imposibil
- PDF cu previzualizare, titlu, semnături și mai multe orare pe pagină; export Excel; zilele sus sau pe lateral, tabel și de la dreapta la stânga; culori alese de dumneavoastră
- pagină cu orarul pentru telefon, care merge și fără internet
- suplinirea profesorilor, pentru o zi sau pentru mai multe săptămâni, cu mutarea orelor din acea zi, registru și statistică
- când nimeni nu poate suplini: orarul acelei zile refăcut, fără ferestre la clase
- planificarea profesorilor de serviciu; profesori și săli libere la fiecare oră
- pregătirea anului școlar următor, unirea a două școli, salvarea unei copii fără numele reale
- după o întrerupere de curent, recuperarea orarului găsit până atunci

<img width="1919" height="1050" alt="image" src="https://github.com/user-attachments/assets/9f59f73c-7038-44df-8b68-64fa84f14fab" />


Ghid de utilizare cu imagini: [română](Ghid-de-utilizare-FET-interfata-noua.pdf) · [English](User-guide-FET-new-interface.pdf)

Lista completă: [FET-7.14.2-modificari.txt](FET-7.14.2-modificari.txt)

## Instalare
### Windows 10 sau 11
1. Descărcați `fet-7.14.2-interfata-noua-windows.zip` din secțiunea **Releases**.
2. Dezarhivați tot dosarul (clic dreapta, *Extract All*) și deschideți `fet.exe`.
3. Programul nu este semnat digital, deci Windows poate afișa un avertisment. Descărcați-l numai de aici.

### Linux Mint 22
1. Descărcați `fet-7.14.2-interfata-noua-mint22.tar.xz` din secțiunea **Releases**.
2. Dezarhivați și deschideți `bin/fet`.
3. Pentru încercare, deschideți `exemple/scoala-demonstrativa.fet`.

### macOS 12 sau mai nou
1. Descărcați `fet-7.14.2-interfata-noua-macos.dmg` din secțiunea **Releases**, dacă este în listă. Este compilat automat de GitHub și nu a fost încă testat.
2. Trageți `fet` în *Applications*.
3. Programul nu este semnat. La prima pornire permiteți-l din *System Settings → Privacy & Security*.

## Codul sursă
Arhiva `fet-7.14.2-interfata-noua-sursa.tar.xz`, din aceeași secțiune **Releases**, conține codul complet al acestei versiuni.
Compilare cu Qt 6: `qmake fet.pro`, apoi `make`.
Modificările față de FET oficial sunt în `fet-7.14.2-interfata-noua.patch`.

## Origine și licență
- FET: © Liviu Lalescu, Volker Dirr și colaboratorii FET.
- Motorul de generare rapid: patch-urile lui pookey, <https://github.com/pookey/fet-rattle>.
- Interfața nouă și celelalte modificări: decembrie 2026, scrise cu ajutorul unui asistent AI (Claude).

Licența este **GNU AGPL versiunea 3**, ca la FET; vedeți fișierul [LICENSE](LICENSE).
Programul este oferit fără nicio garanție. Pachetul conține și bibliotecile Qt, cu licențele lor în `share/doc/fet/licenses` (Linux) sau `doc/licenses` (Windows).

---
**English:** unofficial modified version of FET 7.14.2 (December 2026), not made or supported by the FET authors. For Linux Mint 22, Windows 10/11 and macOS 12 or later. It adds a new main window, moving activities with the mouse, a faster engine (patches by pookey), repair and improvement of timetables, PDF, Excel and phone output, a step-by-step assistant, alternatives when no timetable is possible, teacher norms and groups, pages on which teachers choose their hours on the phone and somebody else can fill in who teaches what, yellow preferences, a what-if check, substitutions and duty planning, PDF and Excel with the days on the side or from right to left, preparing the next school year, joining two schools, and saving a copy without the real names. See the [user guide](User-guide-FET-new-interface.pdf). GNU AGPL v3. The complete source is in Releases.
