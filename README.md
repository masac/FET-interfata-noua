# FET cu interfață nouă (versiune neoficială)

Versiune modificată a programului liber de făcut orare **FET 7.14.2**, pentru Linux Mint 22.
**Nu este versiunea oficială** și nu este făcută sau susținută de autorii FET. Programul oficial se găsește la <https://lalescu.ro/liviu/fet/>.

> Versiune de test. Lucrați pe copii ale fișierelor `.fet`.

## Ce are în plus
- fereastră principală cu butoane mari și orarul întregii școli
- mutarea orelor cu mouse-ul, cu lista suprapunerilor
- introducerea rapidă a datelor și verificarea lor
- generare mai rapidă și mai multe căutări în paralel
- repararea și îmbunătățirea unui orar existent
- PDF cu previzualizare, export Excel, suplinirea profesorilor
  <img width="1919" height="1048" alt="image" src="https://github.com/user-attachments/assets/4744a681-00ab-45eb-a40c-1c4cfdfea9d2" />


Lista completă: [FET-7.14.2-modificari.txt](FET-7.14.2-modificari.txt)

## Instalare
1. Descărcați `fet-7.14.2-interfata-noua-mint22.tar.xz` din secțiunea **Releases**.
2. Dezarhivați și deschideți `bin/fet`.
3. Pentru încercare, deschideți `exemple/scoala-demonstrativa.fet`.

## Codul sursă
Arhiva `fet-7.14.2-interfata-noua-sursa.tar.xz`, din aceeași secțiune **Releases**, conține codul complet al acestei versiuni.
Compilare cu Qt 6: `qmake fet.pro`, apoi `make`.
Modificările față de FET oficial sunt în `fet-7.14.2-interfata-noua.patch`.

## Origine și licență
- FET: © Liviu Lalescu, Volker Dirr și colaboratorii FET.
- Motorul de generare rapid: patch-urile lui pookey, <https://github.com/pookey/fet-rattle>.
- Interfața nouă și celelalte modificări: decembrie 2026, scrise cu ajutorul unui asistent AI (Claude).

Licența este **GNU AGPL versiunea 3**, ca la FET; vedeți fișierul [LICENSE](LICENSE).
Programul este oferit fără nicio garanție. Pachetul conține și bibliotecile Qt, cu licențele lor în `share/doc/fet/licenses`.

---
**English:** unofficial modified version of FET 7.14.2 (December 2026), not made or supported by the FET authors. It adds a new main window, moving activities with the mouse, a faster engine (patches by pookey), repair and improvement of timetables, PDF and Excel output. GNU AGPL v3. The complete source is in Releases.
