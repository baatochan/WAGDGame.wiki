Cała nasza gra została napisana w jednym module, więc ten podpunkt jest bardziej wyjaśnieniem działania poszczególnych procesów znajdujących się w module VGADisplay.

## Sygnały wejściowe i wyjściowe

```vhdl
entity VGADisplay is
	Port ( Clk_50MHz   : in   STD_LOGIC; -- Sygnał zegara

	       POSITION_IN : in   signed (13 downto 0); -- Nieprzetworzony sygnał z wejścia ADC, z kanału A

	       RESUME_BTN  : in   STD_LOGIC; -- Sygnał z lewego przycisku, resetujący grę

	       VGA_R       : out  STD_LOGIC; -- Sygnał koloru czerwonego do wyjścia VGA
	       VGA_G       : out  STD_LOGIC; -- Sygnał koloru zielonego do wyjścia VGA
	       VGA_B       : out  STD_LOGIC; -- Sygnał koloru niebieskiego do wyjścia VGA
	       VGA_HS      : out  STD_LOGIC; -- Sygnał HorizontalSync do wyjścia VGA
	       VGA_VS      : out  STD_LOGIC; -- Sygnał VerticalSync do wyjścia VGA

	       AMP_WE      : out  STD_LOGIC; -- Sygnał uruchamiający ADC
	       AMP_DI      : out  STD_LOGIC_VECTOR (7 downto 0); -- Sygnał czułości ADC
	       ADC_Start   : out  STD_LOGIC ); -- Sygnał wysyłający żądanie pobrania wartości ADC
end VGADisplay;
```

## Sygnały wewnętrzne

```vhdl
architecture Behavioral of VGADisplay is
	Signal vs_counter : INTEGER; -- Sygnał zliczający linijkę, która aktualnie jest rysowana na ekranie. Przyjmuje wartości z przedziału szerszego niż [0, 599] z uwagi na „retrace time”.
	Signal hs_counter : INTEGER; -- Sygnał zliczający aktualnie rysowany piksel w linijce (tak samo uwzględnia „retrace time”, a więc wartości ujemne stąd typ integer.
	-- vs_counter i hs_counter to główne sygnały odpowiadające za synchronizację czasową wszystkich działań w module, zaraz po zegarze.

	Signal playerPositionX : INTEGER := 400; -- Sygnał przechowujący aktualną pozycję X gracza.
	-- playerPositionY := 500; -- Pozycja Y gracza jest ustawiona na stałe w kodzie na wartość 500px


	type Point is array (1 downto 0) of INTEGER; -- Nasz typ danych – punkt/piksel
	type BombArray is array (4 downto 0) of Point; -- Nasz typ – tablica 5 punktów

	Signal bombsPosition : BombArray := ( (50, -2850), (200, -2650), (400, -2450), (600, -2250), (750, -2050) ); -- -2000 to get few seconds before first bomb, 200 difrence between them to not get them falling all in the same time
	-- bombsPosition(x)(1) -> x position; bombsPosition(x)(0) -> y position;
	-- Sygnał będący tablicą, przechowujący pozycję 5 punktów – pięciu bomb, które aktualnie spadają na gracza. Przypisywane wartości to początkowe wartości gry. Wartości X są rozłożone w miarę równomiernie po całym ekranie, wartości Y mają duża wartość, by nie spadały przez chwilę od uruchomienia gry i dodatkowo mają pomiędzy sobą odstęp, by nie spadały w jednej linii.

	Signal rand800 : unsigned (9 downto 0); -- Sygnał przechowujący aktualną „pseudolosową” wartość modulo 800, która jest wykorzystywana do losowej pozycji bomby po upadku

	Signal colision : STD_LOGIC := '0'; -- Sygnał przechowujący stan końca gry, gdy ‘1’ gra jest skończona i trzeba zresetować przyciskiem.
begin
```

## Procesy odpowiedzialne za działanie VGA

```vhdl
HorizontalSync : process ( Clk_50MHz, hs_counter ) is
begin
	if ( rising_edge(Clk_50MHz) ) then
		if ( hs_counter < -64 ) then
			VGA_HS <= '0';
		else
			VGA_HS <= '1';
		end if;
	end if;
end process;
```
Proces `HorizontalSync` odpowiada za nadawanie sygnału `HorizontalSync` dla VGA. Nadawany jest on, gdy `hs_counter` jest w przedziale [-184, -65].

```vhdl
VerticalSync : process ( Clk_50MHz, vs_counter ) is
begin
	if ( rising_edge(Clk_50MHz) ) then
		if ( vs_counter < -23 ) then
			VGA_VS <= '0';
		else
			VGA_VS <= '1';
		end if;
	end if;
end process;
```
Proces `VerticalSync` odpowiada za nadawanie sygnału `VerticalSync` dla VGA. Nadawany jest on gdy `vs_counter` jest w przedziale [-29, -24].

```vhdl
PixelCounters : process ( Clk_50MHz, hs_counter, vs_counter ) is
begin
	if ( falling_edge(Clk_50MHz) ) then
		if ( hs_counter = 855 ) then
			hs_counter <= -184;
			if ( vs_counter = 636 ) then
				vs_counter <= -29;
			else
				vs_counter <= vs_counter + 1;
			end if;
		else
			hs_counter <= hs_counter + 1;
		end if;
	end if;
end process;
```
PixelCounters to główny proces zarządzający timingiem w naszej grze. Dba on by `hs_counter` i `vs_counter` były w swoich zakresach.

Z tego co widzimy `hs_counter` przyjmuje wartości w przedziale [-184, 855]. Okres ten dzieli się na:

* Sygnał Sync [-184, -65]
* Front Porch [-64, -1]
* Czas wyświetlania [0, 799]
* Back porch [800, 855]

Sygnał `vs_counter` działa analogicznie, w przedziałach: [-29, -24], [-23, -1], [0, 599] i [600, 636].

## Proces odpowiedzialny za działanie ADC

```vhdl
ADCSync : process ( Clk_50MHz, hs_counter, vs_counter ) is
begin
	if ( rising_edge(Clk_50MHz) ) then
		if ( hs_counter = 0 and vs_counter = 0 ) then
			AMP_DI <= X"11";
			AMP_WE <= '1';
		elsif ( hs_counter = 800 and vs_counter = 600 ) then
			ADC_Start <= '1';
		else
			ADC_Start <= '0';
			AMP_WE <= '0';
		end if;
	end if;
end process;
```
Proces ten generuje sygnały startujące ADC i sygnał odczytujący ADC.

Start następuje w pikselu (0, 0), odczyt (800, 600) (już poza zakresem rysowania klatki). Poprzez resztę pikseli sygnały są ustawione na 0.

## Proces odpowiedzialny za rysowanie

```vhdl
Print : process ( vs_counter, hs_counter, playerPositionX, bombsPosition ) is
begin
if ( rising_edge(Clk_50MHz) ) then
	if ( hs_counter > 0 and hs_counter < 799 and vs_counter > 0 and vs_counter < 599 ) then
		if (hs_counter > playerPositionX - 20 and hs_counter < playerPositionX + 20 and vs_counter > 490 and vs_counter < 510) then
			-- print player
			VGA_R <= '1';
			VGA_G <= '0';
			VGA_B <= '1';
		elsif ( hs_counter > bombsPosition(0)(1) - 5 and hs_counter < bombsPosition(0)(1) + 5 and vs_counter > bombsPosition(0)(0) - 10 and vs_counter < bombsPosition(0)(0) + 10 ) then
			-- print bomb 0
			VGA_R <= '0';
			VGA_G <= '1';
			VGA_B <= '0';
		elsif ( hs_counter > bombsPosition(1)(1) - 5 and hs_counter < bombsPosition(1)(1) + 5 and vs_counter > bombsPosition(1)(0) - 10 and vs_counter < bombsPosition(1)(0) + 10 ) then
			-- print bomb 1
			VGA_R <= '0';
			VGA_G <= '1';
			VGA_B <= '0';
		elsif ( hs_counter > bombsPosition(2)(1) - 5 and hs_counter < bombsPosition(2)(1) + 5 and vs_counter > bombsPosition(2)(0) - 10 and vs_counter < bombsPosition(2)(0) + 10 ) then
			-- print bomb 2
			VGA_R <= '0';
			VGA_G <= '1';
			VGA_B <= '0';
		elsif ( hs_counter > bombsPosition(3)(1) - 5 and hs_counter < bombsPosition(3)(1) + 5 and vs_counter > bombsPosition(3)(0) - 10 and vs_counter < bombsPosition(3)(0) + 10 ) then
			-- print bomb 3
			VGA_R <= '0';
			VGA_G <= '1';
			VGA_B <= '0';
		elsif ( hs_counter > bombsPosition(4)(1) - 5 and hs_counter < bombsPosition(4)(1) + 5 and vs_counter > bombsPosition(4)(0) - 10 and vs_counter < bombsPosition(4)(0) + 10 ) then
			-- print bomb 4
			VGA_R <= '0';
			VGA_G <= '1';
			VGA_B <= '0';
			VGA_B <= '0';
		elsif ( colision = '1' ) then
			-- print red game over background
			VGA_R <= '1';
			VGA_G <= '0';
			VGA_B <= '0';
		else
			-- print black background
			VGA_R <= '0';
			VGA_G <= '0';
			VGA_B <= '0';
		end if;
	else
		-- set 0 to secure vga output and not get random lines
		VGA_R <= '0';
		VGA_G <= '0';
		VGA_B <= '0';
	end if;
end if;
end process;
```
Jest to proces rysujący wszystkie elementy na ekranie.

Jego działanie jest następujące:
1. Jeśli wartości `hs_counter` i `vs_counter` nie są w przedziale (0, 799) i (0, 599) to ma ustawić RGB na `000`, aby zapobiec dziwnym liniom. W trakcie analizy kodu do dokumentacji zauważyliśmy, że warunek powinien być w przedziale [0, 799] i [0, 599], więc w tym momencie zostawiamy po jednym czarnym pikselu na obrzeżach.
1. Jeśli się w tym przedziale znajdują to ma rysować obiekty w kolejności:
	* Gracz
	* Bomba 0
	* …
	* Bomba 4
	* Czerwone tło gry (gdy wykryto kolizję i gra się skończyła)
	* Czarne tło

Kolejność ma znaczenie tylko jeśli obiekty by na siebie nachodziły (co oczywiście czasem się zdarza, zwłaszcza jeśli chodzi o tło).

Warunki do rysowania poszczególnych obiektów są tak skomplikowane, ponieważ pozycja obiektów jest przechowywana jako punkt, a obiekty są rysowane jako prostokąty (a nie pojedyncze piksele).

Rozmiary obiektów:
* Gracz – prostokąt 39x18px
* Bomba – prostokąt 9x19px

Tak dziwne i nierówne rozmiary obiektów są spowodowane tym samym błędem co to, że zostawiamy 1px krawędzi.

## Procesy logiki gry

```vhdl
CalculatePlayerPos : process ( POSITION_IN ) is
	variable temp : INTEGER;
begin
	if ( rising_edge(Clk_50MHz) and colision = '0' ) then
		temp := to_integer( POSITION_IN );
		temp := temp / 64;
		temp := temp * 3;

		playerPositionX <= 399 + temp;
	end if;
end process;
```
Proces odpowiedzialny za ustawienie aktualnej pozycji gracza.

Do tymczasowej zmiennej przypisuje on aktualną wartość zwróconą przez ADC. ADC zwraca wartość w przedziale [-8192, 8191], więc musimy ją „obrobić”, aby nadawała się do użycia. Biorąc jej 3/64 otrzymujemy wartość w przedziale [-384, 383], która praktycznie idealnie nadaje się nam do poruszania 39px platformą po 800px ekranu.

Po zmniejszeniu zakresu zmiennej temp ustawiamy gracza na środek ekranu i dodajemy ten „offset”.

W trakcie analizy kodu do dokumentacji zauważyliśmy, że proces ten, mógłby wykonywać się raz na klatkę, ponieważ raz na klatkę odczytywana jest nowa wartość z ADC. Zmniejszyło by to znacząco ilość obliczeń układu w trakcie pracy programu.

```vhdl
CalculateBombsPos : process ( hs_counter, vs_counter, bombsPosition ) is
begin
	if ( rising_edge(Clk_50MHz) ) then
		if ( colision = '0' ) then
			if ( hs_counter = 855 and vs_counter = 636 ) then
				if ( bombsPosition(0)(0) >= 650 ) then --despawn below the screen
					bombsPosition(0)(1) <= to_integer( rand800 );
					bombsPosition(0)(0) <= -12; --spawn above screen
				else
					--move 7 pixels down every frame
					bombsPosition(0)(0) <= bombsPosition(0)(0) + 7;
				end if;
			end if;
			if ( hs_counter = 855 and vs_counter = 636 ) then
				if ( bombsPosition(1)(0) >= 650 ) then --despawn below the screen
					bombsPosition(1)(1) <= to_integer( rand800 );
					bombsPosition(1)(0) <= -12; --spawn above screen
				else
					--move 7 pixels down every frame
					bombsPosition(1)(0) <= bombsPosition(1)(0) + 7;
				end if;
			end if;
			if ( hs_counter = 855 and vs_counter = 636 ) then
				if ( bombsPosition(2)(0) >= 650 ) then --despawn below the screen
					bombsPosition(2)(1) <= to_integer( rand800 );
					bombsPosition(2)(0) <= -12; --spawn above screen
				else
					--move 7 pixels down every frame
					bombsPosition(2)(0) <= bombsPosition(2)(0) + 7;
				end if;
			end if;
			if ( hs_counter = 855 and vs_counter = 636 ) then
				if ( bombsPosition(3)(0) >= 650 ) then --despawn below the screen
					bombsPosition(3)(1) <= to_integer( rand800 );
					bombsPosition(3)(0) <= -12; --spawn above screen
				else
					--move 7 pixels down every frame
					bombsPosition(3)(0) <= bombsPosition(3)(0) + 7;
				end if;
			end if;
			if ( hs_counter = 855 and vs_counter = 636 ) then
				if ( bombsPosition(4)(0) >= 650 ) then --despawn below the screen
					bombsPosition(4)(0) <= -12; --spawn above screen
					bombsPosition(4)(1) <= to_integer( rand800 );
				else
					--move 7 pixels down every frame
					bombsPosition(4)(0) <= bombsPosition(4)(0) + 7;
				end if;
			end if;
		end if;
		-- reset bomb pos if button pressed
		if ( RESUME_BTN = '1' ) then
			bombsPosition <= ( (50, -2850), (200, -2650), (400, -2450), (600, -2250), (750, -2050) );
		end if;
	end if;
end process;
```
Jest to proces, który dla każdej bomby wylicza jej nową pozycję, co klatkę obrazu.

Na początku sprawdza, czy nie nastąpiła kolizja. Jeśli nastąpiła to nie wylicza nowych wartości, a w momencie zresetowania gry przywraca bomby na pozycje startowe.

Jeśli kolizja nie nastąpiła to dla każdej bomby sprawdza, czy wypadła z ekranu i jeśli tak to przesuwa ją na górę w nowej losowej pozycji (korzystając z sygnału `rand800`, który działa jak aktualna wartość pseudolosowa modulo 800). Bomba chwilę leci poza ekranem, by gracz nie miał odczucia, że ta nowa bomba to dokładnie ta sama co właśnie udało mu się ominąć, a nowa nadlatująca w niego.

Jeśli nie wypadła z ekranu, to po prostu przesuwa ją w dół, o 7px, co klatkę. Stwierdziliśmy, że jest to w miarę optymalna prędkość do gry.

```vhdl
CheckIfColiosion : process ( Clk_50MHz, hs_counter, vs_counter, bombsPosition, playerPositionX ) is
begin
	if ( rising_edge(Clk_50MHz) and hs_counter = 801 and vs_counter = 601 ) then
		-- once per frame check if colision occurs
		if ( hs_counter = 801 and vs_counter = 601 ) then
			if ( abs( playerPositionX - bombsPosition(0)(1) ) < 25 and abs( 500 - bombsPosition(0)(0) ) < 20 ) then
				colision <= '1';
			elsif ( abs( playerPositionX - bombsPosition(1)(1) ) < 25 and abs( 500 - bombsPosition(1)(0) ) < 20 ) then
				colision <= '1';
			elsif ( abs( playerPositionX - bombsPosition(2)(1) ) < 25 and abs( 500 - bombsPosition(2)(0) ) < 20 ) then
				colision <= '1';
			elsif ( abs( playerPositionX - bombsPosition(3)(1) ) < 25 and abs( 500 - bombsPosition(3)(0) ) < 20 ) then
				colision <= '1';
			elsif ( abs( playerPositionX - bombsPosition(4)(1) ) < 25 and abs( 500 - bombsPosition(4)(0) ) < 20 ) then
				colision <= '1';
			end if;
		end if;
		-- resume game if button pressed
		if ( RESUME_BTN = '1' ) then
			colision <= '0';
		end if;
	end if;
end process;
```
Jest to proces sprawdzający czy nastąpiła kolizja gracza z bombą.

Sprawdzenie polega na wyliczeniu odległości pomiędzy pozycjami gracza i każdej bomby po kolei uwzględniając ich faktyczne rozmiary (a nie, że są pikselami). Również tutaj jest możliwość, że całkiem skrajne wartości, gdy bomba tylko leciutko dotyka gracza nie zostaną wykryte, jednak z uwagi na tempo gry i niedokładność potencjometru, jest to nie odczuwalne w trakcie gry.

Gdy kolizja zostanie wykryta następuje ustawienie flagi kolizji, co zmienia działanie procesów opisanych wyżej. Gdy wciśnięty zostaje przycisk restartu gry, flaga jest kasowana i gra zaczyna działać dalej (inne procesy resetują jej stan do stanu początkowego).

## Procesy pomocnicze

```vhdl
CalculateRand : process ( Clk_50MHz, POSITION_IN ) is
begin
	if ( rising_edge(Clk_50MHz) ) then
		if ( rand800 < 800 ) then
			rand800 <= rand800 + 1 + unsigned( POSITION_IN(1 downto 0) );
		else
			rand800 <= (others => '0');
		end if;
	end if;
end process;
```
Jest to generator liczby pseudolosowej modulo 800.

Co „tick” zegara do sygnału dodawana jest liczba od 1 do 4 (1 zawsze, plus wartość dwóch najmłodszych bitów ADC, które mogą mieć wartość [0, 3]).

Gdy 800 zostanie przekroczone następuje wyzerowanie sygnału.

Odwołując się do tego sygnału później mamy za każdym razem inną losową wartość, jeśli odwołania te następują w jakiejś odległości czasowej od siebie.
