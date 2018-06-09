Obraz VGA podawany jest liniami, od lewej do prawej, z góry na dół.

Co „tick” zegara na wyjściach R, G i B podaje się wartość jaki kolor powinien przyjąć piksel (jeden piksel na „tick” zegara).

Jednak poza podawaniem danych poszczególnych pikseli w każdej linii i pomiędzy końcem jednej klatki obrazu, a początkiem drugiej jest tzw. „retrace time”, połączony z sygnałami `HorizontalSync` i `VerticalSync`, który zapewnia odpowiednią synchronizacje obrazu na monitorze.

W trakcie „retrace-time” wartości RGB powinny być ustawione na `000`.

Więcej szczegółów jest opisane przy opisie procesów odpowiedzialnych za VGA.

Dokładny opis jak to działa, na przykładzie poziomej linii i rozdzielczości `640x480px, 60Hz` podany jest w User Guidzie do naszej płytki.

Wartości dla naszej rozdzielczości `800x600px, 72Hz` znaleźliśmy na stronie VGA Signal Timings, załączonej w spisie literatury.
