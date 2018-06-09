Dokładny opis działania portu ADC znajduje się w User Guidzie, wypisanym w spisie literatury.

Port ADC na płytce, na której pracowaliśmy działa pod zegarem 50MHz. Posiada dwa kanały umożliwiając pracę potencjometru (jeden kanał) lub joysticka (dwa kanały). Nasz projekt wykorzystuje potencjometr, czyli jeden kanał – kanał A.

Są dwa moduły odpowiedzialne za jego pracę – „LTC 6912-1 AMP” i „LTC 1407A-1 ADC”.

Cała obsługa tego portu w naszym projekcie odbywa się za pomocą modułu czarnej skrzynki `ADC_Ctrl`.

Aby wystartować port ADC należy skrzynce `ADC_Ctrl` podać sygnał `AMP_WE` i 8 bitowy sygnał `AMP_DI` odpowiedzialny za czułość portu ADC na kanale A i B (jest on wykorzystywany przez moduł „LTC 6912-1 AMP”).

Mimo wykorzystania tylko jednego kanału nasz sygnał `AMP_DI` to 00010001, czyli maksymalna czułość dla obu kanałów (dokładny opis innych wartości w User Guidzie).

Teoretycznie sygnał `AMP_WE` można podać tylko raz na działanie programu jednak korzystając z rady dr Sugiera podajemy ten sygnał co klatkę obrazu, gdy przetwarzany jest piksel (0,0), ponieważ zapewnia to stabilniejszą pracę.

Aby odczytać aktualną wartość kanałów ADC należy skrzynce `ADC_Ctrl` podać sygnał `ADC_Start`. Skrzynka `ADC_Ctrl` podaje wtedy sygnał CONV. Jest on wykorzystywany przez moduł „LTC 1407A-1 ADC” i powoduje on odczyt wartości i zwrócenie jej na sygnały ADC_DOA i ADC_DOB skrzynki `ADC_Ctrl`.

Sygnał podawany na wyjściach `ADC_DOA` i `ADC_DOB` jest podawany w formie 14 bitowej wartości typu signed w przedziale [0x2000, 0x1FFF], czyli w dziesiętnym [-8192, 8191].

Sygnał `ADC_Start` podajemy pod koniec klatki, w trakcie tzw. „retrace time”, w momencie gdy rysowany byłby piksel (801, 801) (taki piksel nie istnieje w naszej rozdzielczości).
