# Roadmap

## Następny projekt — bot RL do Gomoku

- Wykorzystać istniejące `board_games::gomoku::engine::Game` jako źródło stanu partii, legalnych ruchów i wyniku.
- Przygotować pierwszy eksperyment treningowy i porównać wyniki nowego bota z botem heurystycznym. Pokazać grę wytrenowanego bota w obecnej aplikacji Gomoku.
- Ustalić reprezentację obserwacji i akcji, nagrody oraz bibliotekę przy projektowaniu eksperymentu.

## Dalsze poprawki

- **Grafy.** Usunąć ryzyko przepełnienia sumy wag w obu implementacjach Dijkstry. Dodać regresję dla kosztu większego niż `u32::MAX` i sprawdzić ją w debug oraz release. Doprecyzować obsługę brakujących wierzchołków i kontrakty operacji zależnych od rodzaju grafu.
- **GUI.** Ustalić, do której tury wraca cofanie ruchu w Gomoku przeciw botowi i jak zatrzymać pojedynek botów. Uporządkować niedokończony tryb bot–bot w kółku i krzyżyku.
- **Pozostałe ćwiczenia.** Sprawdzić próg powiększania słownika i obsługę błędnych lub nieobsługiwanych plików wejściowych w solverze labiryntu.
- **Weryfikacja.** Dodać CI dla workspace z kontrolą formatowania i testami obu pakietów. Zweryfikować ostrzeżenia Clippy przed ustaleniem polityki lintów.
- **Przeszukiwanie Gomoku.** Zachować zapisane pozycje jako materiał do regresji. Przed ewentualną zmianą głębokości, tablicą transpozycji lub dalszymi optymalizacjami zmierzyć obecny czas decyzji na stałym zestawie pozycji.

Scenariusz F2/I9 jest już objęty przechodzącym testem. GUI Gomoku pokazuje stan myślenia bota i prowadzi wyszukiwanie w osobnym wątku. Aktualnie używa głębokości 5.

## Archiwum

- [Pierwotny plan nauki Rusta](archive/rust_learning_plan.md)
- [Pierwotny plan Gomoku](archive/gomoku_plan.md)
