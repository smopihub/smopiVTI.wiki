Video Time Inserter (VTI) to urządzenie które pobiera informację o aktualnym czasie z zegarów atomowych systemu GPS i umieszcza ją w analogowym sygnale telewizyjny (PAL lub NTSC), znakując każdą klatkę dokładnym (+/- 1ms) czasem jej rejestracji. Zastosowań takiego urządzenia może być wiele. Ja chciałbym je użyć podczas obserwacji astronomicznych - głównie podczas zakryć gwiazd przez Księżyc i planetoidy do dokładnego wyznaczenia momentu zjawiska.

**Użyte podzespoły**
* Arduino UNO R3 - jest podstawową i zarazem najpopularniejszą wersją z całej serii. Płytka zawiera mikrokontroler ATmega328, wyposażony w 14 cyfrowych wejść/wyjść z czego 6 można używać jako wyjścia PWM (np. do sterowania silnikami) i 6 jako analogowe wejścia. Układ taktowany jest sygnałem zegarowym o częstotliwości 16MHz,
* odbiornik GPS u-blox NEO-6m, można nabyć za stosunkowo niewielkie pieniądze. Ważne aby wyprowadzony był sygnał PPS który jest wykorzystany do precyzyjnej synchronizacji czasu,
* OSDshield.pngVideo OSD Shield - moduł który kupiłem jest oparty na układzie scalonym MAX7456 OSD.

