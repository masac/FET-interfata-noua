# FET with a new interface (unofficial version)

[Română](README.md) · **English**

A modified version of the free timetabling program **FET 7.14.2**, for Linux Mint 22, Windows 10/11 (64-bit) and macOS 12 or later.
**This is not the official version** and it is not made or supported by the authors of FET. The official program is at <https://lalescu.ro/liviu/fet/>.

> Test version. Work on copies of your `.fet` files.

User guide with pictures: [English](User-guide-FET-new-interface.pdf) · [română](Ghid-de-utilizare-FET-interfata-noua.pdf)

## What it adds
- a main window with large buttons and the timetable of the whole school
- moving lessons with the mouse, with the list of the conflicts
- a step-by-step assistant for the first use
- quick data input, with changes in the same table, copying to parallel classes, and checks
- a page on which the teachers choose on the phone when they can come; the program reads their answers
- a page on which somebody else fills in who teaches what; only the differences are loaded
- preferences of the teachers, respected if possible
- teacher norms, compared with the hours given, and limits for whole groups of teachers
- faster generation and more searches in parallel
- repairing and improving an existing timetable, for all the teachers or for a single one
- when no timetable is possible: alternatives, and which conditions contradict each other
- a diagnosis of the timetable, which marks the problems that have a solution
- "What if...?": what the request of a teacher would mean for the others
- PDF with preview, titles, signatures and more timetables on a page; Excel export; days above or on the side; tables also from right to left
- a timetable page for phones, which also works without internet
- substitutions, for a day or for several weeks, with moved lessons, a register and statistics
- teachers on duty; free teachers and rooms at each hour
- preparing the next school year, joining two schools, saving a copy without the real names

## Installation
Download the files from **Releases**.

- **Windows 10 or 11:** unpack `fet-7.14.2-interfata-noua-windows.zip` (right-click, *Extract All*) and open `fet.exe`. The program is not digitally signed, so Windows may show a warning.
- **Linux Mint 22:** unpack `fet-7.14.2-interfata-noua-mint22.tar.xz` and open `bin/fet`.
- **macOS 12 or later:** open `fet-7.14.2-interfata-noua-macos.dmg`, if it is in the list, and drag `fet` to *Applications*. At the first start, allow it in *System Settings → Privacy & Security*. It was not tested yet on a real Mac.

To try it, open `demonstration-school.fet` from the folder `exemple` (Linux and Windows). Each package has a `README.txt` in English.

## Source code
The archive `fet-7.14.2-interfata-noua-sursa.tar.xz`, also in **Releases**, has the complete code of this version.
To build it with Qt 6: `qmake fet.pro`, then `make`. The changes from the official FET are in `fet-7.14.2-interfata-noua.patch`.

## Origin and license
- FET: © Liviu Lalescu, Volker Dirr and the FET contributors.
- The fast generation engine: the patches by pookey, <https://github.com/pookey/fet-rattle>.
- The new interface and the other changes: December 2026, written with the help of an AI assistant (Claude).

The license is **GNU AGPL version 3**, like FET; see [LICENSE](LICENSE). The program comes without any warranty.
