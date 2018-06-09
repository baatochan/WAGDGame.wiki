Naszym głównym źródłem w projekcie jest plik schematu (`adc_test.sch`), który wygląda następująco:

![Schemat](img/schema.png)

Jak widać kod składa się z trzech modułów. Głównym modułem naszej gry, jest moduł `VGADisplay`. Jest to jedyny moduł napisany przez nas i zawiera on całą logikę gry, jak i obsługę VGA.

Moduł `ADC_Ctrl` odpowiada za obsługę portu ADC, a `LCD1x64` za wyświetlanie liczb w formacie szesnastkowym na wbudowanym w płytkę wyświetlaczu. Ekran LCD był wykorzystywany przez nas do debugowania portu ADC i miał być usunięty w końcowym sprzątaniu kodu. Oba moduły są autorstwa dr Sugiera.

Dodatkowo poza schematem i modułami w projekcie znajdują się pliki UCF, które mapują I/O z naszego kodu na I/O płytki. Łącznie znajdują się trzy pliki UCF:
* `GenIO.ucf` – do obsługi zegara i przycisku restartu gry
* `ADC_DAC.ucf` – do obsługi ADC
* `LCD.ucf` – do obsługi LCD (miał być usunięty)

Sygnały wejściowe i wyjściowe są w miarę łatwo zrozumiałe patrząc na schemat:
* `Clk_50MHz` – główny zegar
* `Btn0` – sygnał z lewego przycisku, które resetuje grę
* Sygnały wyjściowe dla VGA – potrzebne do obsługi VGA (więcej o nich w opisie procesów odpowiedzialnych za obsługę i generowanie VGA)
* Sygnały dla ADC i LCD – obsługiwane przez moduły

Sygnały wewnętrzne pomiędzy modułowe to tylko sygnały służące do obsługi ADC napisane przez nas (wyjaśnione w opisie działania protokołu ADC).
