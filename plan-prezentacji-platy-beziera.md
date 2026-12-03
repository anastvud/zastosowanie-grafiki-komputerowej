# Płaty Béziera — plan prezentacji

**Przedmiot:** Matematyczne podstawy grafiki komputerowej

**Czas:** około 46 min 40 s, bez dodatkowych pytań

**Podział:** osoba A — slajdy 1–12, 22 min; osoba B — slajdy 13–30, 24 min 40 s.

Plan i [interaktywna prezentacja](./platy-beziera-prezentacja.html) mają tę samą numerację. Slajdy 1–22 odpowiadają skryptowi PDF; nowe slajdy 23–29 rozszerzają zastosowania w grafice, a slajd 30 odpowiada podsumowaniu ze skryptu, pierwotnie oznaczonemu jako slajd 23. Względem czasów podanych przy slajdach w skrypcie dodano 6 min 20 s na zastosowania i 30 sekund na przykład liczbowy. Aby zachować zbliżony podział czasu, osoba A przedstawia także slajd 12, przypisany w skrypcie osobie B. Warto przećwiczyć całość z zegarkiem.

Skrypt zakłada, że wcześniej omówiono krzywe Béziera. Nie trzeba więc ponownie wyprowadzać całej teorii krzywych: należy pokazać jej rozszerzenie na dwa parametry.

> **Wzory:** w pliku użyto LaTeX w Markdown (`$...$`, `$$...$$`). Do czytelnego wyświetlenia potrzebny jest podgląd Markdown z obsługą matematyki, np. w aktualnym VS Code. W notacji zgodnej ze skryptem $m$ oznacza stopień w kierunku $u$, a $n$ — w kierunku $v$.

## Osoba A — konstrukcja i matematyka płata

### Slajd 1. Płaty Béziera: od krzywej do powierzchni — 1 min 10 s

**Na slajdzie:** Krzywa $\mathbf{C}(t)$ ma jeden parametr, a powierzchnia $\mathbf{S}(u,v)$ — dwa. Łańcuch punktów kontrolnych zastępujemy siatką.

**Co powiedzieć:** Nawiązać do poprzedniego wystąpienia o krzywych. Zapowiedzieć konstrukcję tensorową, pochodne, rendering i łączenie płatów.

**Demonstracja:** Poruszać suwakami $u$ i $v$ na płacie.

### Slajd 2. Powierzchnia parametryczna — 1 min 30 s

**Na slajdzie:**

$$
\mathbf{S}:[0,1]^2\rightarrow\mathbb{R}^3,\qquad
\mathbf{S}(u,v)=(x(u,v),y(u,v),z(u,v)).
$$

**Co powiedzieć:** Kwadrat parametrów odwzorowuje się w przestrzeń 3D. Ustalenie jednego parametru wyznacza krzywą na powierzchni; $u$ i $v$ nie muszą być współrzędnymi $x$ i $y$.

**Demonstracja:** Zmieniać jeden parametr przy drugim stałym.

### Slajd 3. Od punktów do siatki kontrolnej — 1 min 30 s

**Na slajdzie:** Płat dwusześcienny ma stopień 3 w obu kierunkach i siatkę $4\times4=16$ punktów $\mathbf{P}_{ij}$.

**Co powiedzieć:** Cztery narożne punkty kontrolne leżą na płacie; pozostałe na ogół nie. Siatka kontrolna definiuje kształt, ale nie jest powierzchnią.

**Demonstracja:** Przesunąć wewnętrzny punkt w pionie i zaobserwować zmianę płata.

### Slajd 4. Płat jako krzywa zbudowana z krzywych — 2 min

**Na slajdzie:**
1. Dla ustalonego $u$ obliczyć punkt na każdej krzywej określonej przez odpowiedni rząd siatki.
2. Otrzymane punkty potraktować jako punkty kontrolne krzywej w kierunku $v$.
3. Obliczyć na niej punkt dla wybranego $v$.

**Co powiedzieć:** Można wykonać operacje w odwrotnej kolejności. Iloczyn tensorowy oznacza tu mnożenie jednowymiarowych funkcji bazowych z obu kierunków.

**Demonstracja:** Pokazać kolejne interpolacje na diagramie de Casteljau.

### Slajd 5. Definicja matematyczna płata Béziera — 2 min 30 s

**Na slajdzie:**

$$
\mathbf{S}(u,v)=
\sum_{i=0}^{m}\sum_{j=0}^{n}
B_i^m(u)B_j^n(v)\mathbf{P}_{ij},
\qquad (u,v)\in[0,1]^2,
$$

$$
B_i^m(t)=\binom{m}{i}t^i(1-t)^{m-i}.
$$

**Co powiedzieć:** Waga punktu kontrolnego jest iloczynem dwóch wielomianów Bernsteina. Dla $m=n=3$ we wzorze występuje 16 składników; nie trzeba ich wszystkich rozwijać.

**Demonstracja:** Wskazać na siatce punkt $\mathbf{P}_{ij}$ i wyjaśnić znaczenie jego indeksów.

### Slajd 6. Najważniejsze własności — 1 min 30 s

**Na slajdzie:**

$$
B_i^m(u)B_j^n(v)\geq0,\qquad
\sum_{i=0}^{m}\sum_{j=0}^{n}B_i^m(u)B_j^n(v)=1.
$$

- Płat znajduje się w otoczce wypukłej punktów kontrolnych.
- Przekształcenia afiniczne można zastosować bezpośrednio do punktów kontrolnych.

**Co powiedzieć:** Punkt płata jest kombinacją wypukłą punktów siatki. Otoczka umożliwia m.in. szybkie odrzucanie fragmentów w testach widoczności i przecięć.

**Demonstracja:** Pokazać płat i jego siatkę; diagram nie rysuje samej otoczki wypukłej.

### Slajd 7. Krzywe izoparametryczne i brzegi — 1 min 10 s

**Na slajdzie:** Przy stałym $u$ lub $v$ otrzymujemy krzywą Béziera. Brzegi to:

$$
\mathbf{S}(0,v),\quad\mathbf{S}(1,v),\quad
\mathbf{S}(u,0),\quad\mathbf{S}(u,1).
$$

**Co powiedzieć:** Brzegi są wyznaczone przez zewnętrzne rzędy siatki. Dzięki temu łączenie płatów można analizować poprzez ich krzywe brzegowe.

**Demonstracja:** Ustawić $u=0$ i zmieniać $v$.

### Slajd 8. Algorytm de Casteljau w dwóch wymiarach — 2 min

**Na slajdzie:**

$$
\operatorname{lerp}(\mathbf{A},\mathbf{B},t)
=(1-t)\mathbf{A}+t\mathbf{B}.
$$

Kolejno zredukować rzędy siatki dla $u$, a następnie otrzymane punkty dla $v$.

**Co powiedzieć:** Wynikiem jest ten sam punkt co w definicji Bernsteina. Algorytm umożliwia też dokładny podział płata, do którego wrócimy na slajdzie 17.

**Demonstracja:** Zmieniać $u$ i $v$ i obserwować kolejne interpolacje.

### Slajd 9. Przykład liczbowy: środek płata — 2 min 30 s

**Na slajdzie:** Dla płata dwusześciennego i $u=v=\frac12$ wagi w każdym kierunku wynoszą:

$$
\left(\frac18,\frac38,\frac38,\frac18\right),\qquad
w_{11}=\frac38\cdot\frac38=\frac9{64}.
$$

Jeżeli tylko $\mathbf{P}_{11}$ przesuniemy o $(0,0,2)$, to:

$$
\Delta\mathbf{S}\left(\tfrac12,\tfrac12\right)
=\frac9{64}(0,0,2)=(0,0,0{,}28125).
$$

**Co powiedzieć:** Waga wyjaśnia, dlaczego przesunięcie punktu kontrolnego o dwie jednostki daje mniejszą zmianę położenia środka powierzchni.

**Demonstracja:** Ustawić oba parametry na 0,5. Diagram pokazuje interaktywną siatkę, ale nie odmierza automatycznie przesunięcia o dokładnie dwie jednostki.

### Slajd 10. Postać macierzowa — 1 min 10 s

**Na slajdzie:**

$$
\mathbf{S}(u,v)=U M_B P M_B^{T}V^{T},\qquad
U=[1,u,u^2,u^3],\quad V=[1,v,v^2,v^3].
$$

**Co powiedzieć:** $M_B$ jest macierzą bazową krzywej Béziera, a $P$ zawiera punkty kontrolne. Dla implementacji można osobno obliczać współrzędne $x$, $y$ i $z$. To ta sama algebra zastosowana w dwóch kierunkach.

**Demonstracja:** Wskazać dwa kierunki siatki na diagramie.

### Slajd 11. Pochodne cząstkowe — wyprowadzenie — 3 min

**Na slajdzie:**

$$
\frac{dB_i^m}{du}
=m\left(B_{i-1}^{m-1}-B_i^{m-1}\right),
$$

$$
\mathbf{S}_u
=m\sum_{i=0}^{m-1}\sum_{j=0}^{n}
B_i^{m-1}(u)B_j^n(v)
(\mathbf{P}_{i+1,j}-\mathbf{P}_{ij}).
$$

Analogicznie dla drugiego kierunku:

$$
\mathbf{S}_v
=n\sum_{i=0}^{m}\sum_{j=0}^{n-1}
B_i^m(u)B_j^{n-1}(v)
(\mathbf{P}_{i,j+1}-\mathbf{P}_{ij}).
$$

**Co powiedzieć:** Po przeindeksowaniu pojawiają się różnice sąsiednich punktów kontrolnych. Dla płata dwusześciennego w narożniku $\mathbf{S}_u(0,0)=3(\mathbf{P}_{10}-\mathbf{P}_{00})$ i $\mathbf{S}_v(0,0)=3(\mathbf{P}_{01}-\mathbf{P}_{00})$.

**Demonstracja:** Pokazać dwa wektory styczne, które na następnym slajdzie wykorzystamy do wyznaczenia normalnej.

### Slajd 12. Płaszczyzna styczna i normalna — 2 min

**Na slajdzie:**

$$
\mathbf{N}=
\frac{\mathbf{S}_u\times\mathbf{S}_v}
{\|\mathbf{S}_u\times\mathbf{S}_v\|}.
$$

**Co powiedzieć:** Iloczyn wektorowy daje kierunek prostopadły do obu stycznych. Znormalizowana normalna jest ważna w modelach oświetlenia. Gdy iloczyn jest zerowy, parametryzacja nie jest regularna i ten wzór nie określa normalnej.

**Demonstracja:** Zmienić parametry punktu i obserwować styczne oraz normalną. Po slajdzie przekazać głos osobie B.

## Osoba B — rendering, łączenie płatów i zastosowania

### Slajd 13. Krzywizna powierzchni — 1 min 30 s

**Na slajdzie:**

$$
E=\mathbf{S}_u\cdot\mathbf{S}_u,\quad
F=\mathbf{S}_u\cdot\mathbf{S}_v,\quad
G=\mathbf{S}_v\cdot\mathbf{S}_v,
$$

$$
e=\mathbf{N}\cdot\mathbf{S}_{uu},\quad
f=\mathbf{N}\cdot\mathbf{S}_{uv},\quad
g=\mathbf{N}\cdot\mathbf{S}_{vv},\qquad
K=\frac{eg-f^2}{EG-F^2}.
$$

**Co powiedzieć:** To wzór na krzywiznę Gaussa regularnej powierzchni. Nie trzeba go wyprowadzać; istotne jest to, że drugie pochodne pozwalają badać zmiany kształtu i jakość refleksów w CAD.

**Demonstracja:** Diagram pokazuje styczne i normalną, nie oblicza krzywizny.

### Slajd 14. Siatka kontrolna to nie teselacja — 1 min 30 s

**Na slajdzie:**
- **Siatka kontrolna:** definiuje kształt; jej punkty nie muszą leżeć na płacie.
- **Siatka teselacji:** próbki $\mathbf{S}(u,v)$ połączone w trójkąty.

**Co powiedzieć:** Możemy zmieniać liczbę trójkątów bez zmiany matematycznej definicji płata.

**Demonstracja:** Zmieniać suwak „Podziały” i porównać rzadką oraz gęstą siatkę.

### Slajd 15. Od płata do trójkątów na GPU — 2 min

**Na slajdzie:**

`punkty kontrolne → TCS → generator teselacji → TES → trójkąty → rasteryzacja`

**Co powiedzieć:** W przykładowym potoku OpenGL opcjonalny *Tessellation Control Shader* może określać poziomy podziału. Generator teselacji tworzy współrzędne parametryczne, a *Tessellation Evaluation Shader* może na ich podstawie obliczyć $\mathbf{S}(u,v)$ i normalną. Generator sam nie zna wzoru płata.

**Demonstracja:** Zmieniać gęstość siatki. Diagram pokazuje wynik próbkowania, nie rzeczywisty potok GPU.

### Slajd 16. Teselacja adaptacyjna — 1 min 30 s

**Na slajdzie:** Poziom podziału zależy np. od rozmiaru powierzchni na ekranie, odległości od kamery i oszacowania błędu. Sąsiednie płaty wymagają zgodnego próbkowania wspólnej krawędzi.

**Co powiedzieć:** Zbyt mało trójkątów ujawnia wielokątny kształt; zbyt wiele niepotrzebnie zwiększa koszt. Niedopasowanie podziału brzegu może powodować szczeliny.

**Demonstracja:** Suwak pokazuje różne poziomy *równomiernej* teselacji; nie jest to implementacja adaptacyjnej teselacji.

### Slajd 17. Subdivision: dokładny podział płata — 1 min 30 s

**Na slajdzie:** Podział de Casteljau w jednym kierunku daje dwa płaty, a następnie w drugim — cztery. Razem opisują dokładnie pierwotną powierzchnię.

**Co powiedzieć:** Przybliżenie pojawia się dopiero po zastąpieniu fragmentów trójkątami. Podział i otoczka wypukła pomagają m.in. w adaptacyjnej teselacji i testowaniu przecięć.

**Demonstracja:** Diagram ilustruje ewaluację de Casteljau; nie pokazuje wyliczonych czterech podpłatów.

### Slajd 18. Dlaczego jeden płat nie wystarcza? — 1 min 30 s

**Na slajdzie:** Pojedynczy płat tensorowy ma prostokątną dziedzinę parametrów. Złożone obiekty wymagają wielu fragmentów i analizy ich złączy.

**Co powiedzieć:** Na wspólnym brzegu interesuje nas zgodność położenia i płaszczyzn stycznych. Możliwe są szczelina, załamanie albo gładkie przejście.

**Demonstracja:** Pokazać dwa sąsiednie płaty; przełączać dostępne warianty połączenia.

### Slajd 19. Ciągłość $C^0$: brak szczeliny — 2 min

**Na slajdzie:** Dla dwóch płatów dwusześciennych o zgodnym kierunku parametru $v$:

$$
\mathbf{A}(1,v)=\mathbf{B}(0,v),\qquad
\mathbf{A}_{3j}=\mathbf{B}_{0j},\quad j=0,\ldots,3.
$$

**Co powiedzieć:** Wspólny rząd punktów kontrolnych zapewnia identyczny brzeg. Nie zapewnia jeszcze zgodnych płaszczyzn stycznych.

**Demonstracja:** Wybrać $C^0$ i pokazać załamanie.

### Slajd 20. Ciągłość $C^1$: zgodne pochodne — 2 min

**Na slajdzie:** Przy założeniach ze slajdu 19:

$$
\mathbf{A}_u(1,v)=\mathbf{B}_u(0,v),\qquad
\mathbf{B}_{1j}-\mathbf{B}_{0j}
=\mathbf{A}_{3j}-\mathbf{A}_{2j}.
$$

**Co powiedzieć:** Poza $C^0$ wymagamy zgodności pochodnych poprzecznych do brzegu. Dla równych stopni sąsiednie punkty są lustrzane względem wspólnego punktu kontrolnego brzegu.

**Demonstracja:** Przełączać $C^0$ i $C^1$.

### Slajd 21. $G^1$ a $C^1$: gładkość i parametryzacja — 1 min 30 s

**Na slajdzie:** W prostym przypadku warunkiem wystarczającym dla $G^1$ jest:

$$
\mathbf{B}_u(0,v)=\lambda\mathbf{A}_u(1,v),\qquad \lambda>0.
$$

**Co powiedzieć:** $C^1$ wymaga równych pochodnych, a $G^1$ — zgodności płaszczyzn stycznych przy regularnym połączeniu. Gdy $\lambda\neq1$, może być $G^1$ bez $C^1$. Ogólny warunek $G^1$ dopuszcza także składową wzdłuż brzegu.

**Demonstracja:** Diagram porównuje tylko $C^0$ i $C^1$; nie prezentuje osobnego przypadku $G^1$.

### Slajd 22. Ograniczenia: B-splajny i NURBS — 1 min 30 s

**Na slajdzie:** Globalny wpływ punktów pojedynczego płata, rosnący stopień i trudności z rozbudowaną topologią. B-splajny zapewniają bardziej lokalną kontrolę; wymierne NURBS potrafią dokładnie opisywać m.in. łuki okręgów.

**Co powiedzieć:** Powiązać ograniczenia Béziera z praktycznymi reprezentacjami w CAD. Płaty Béziera nadal są podstawą do zrozumienia i przetwarzania bardziej złożonych powierzchni.

**Demonstracja:** Przesunąć punkt kontrolny i wskazać zmianę całego wnętrza płata.

### Slajd 23. Przykład grafiki 3D: Utah Teapot — 1 min

**Nowy slajd — poza skryptem.**

**Na slajdzie:** Martin Newell zbudował w 1975 r. model czajnika z płatów Béziera. Model stał się klasycznym obiektem testowym grafiki komputerowej.

**Co powiedzieć:** Wyjaśnić, że części obiektu można opisać osobnymi płatami, a model później próbkować i renderować. Różne historyczne warianty czajnika mają różną liczbę płatów.

**Demonstracja:** Diagram pokazuje ogólny pojedynczy płat, **nie** model czajnika. Jeśli jest internet, można otworzyć [stronę University of Utah o czajniku](https://graphics.cs.utah.edu/teapot/).

### Slajd 24. CAD/CAM: karoserie i skrzydła — 0 min 50 s

**Nowy slajd — poza skryptem.**

**Na slajdzie:** Powierzchnie parametryczne służą do projektowania karoserii, kadłubów samolotów i statków oraz obudów sprzętu elektronicznego. W CAD/CAM często używa się powierzchni B-sklejanych i NURBS, powiązanych z płatami Béziera.

**Co powiedzieć:** Gładkie przejścia i kontrola krzywizny są istotne dla estetyki odbić światła oraz mogą mieć znaczenie dla przepływu. Same płaty nie gwarantują ciągłości krzywizny na złączach: warunki należy osobno narzucić i sprawdzić.

**Demonstracja:** Zmieniać rozpiętość i wypukłość uproszczonego płata przypominającego górną powierzchnię skrzydła. Nie jest to pełny ani aerodynamicznie zweryfikowany model samolotu.

### Slajd 25. Animacja 3D: kształty organiczne — 0 min 50 s

**Nowy slajd — poza skryptem.**

**Na slajdzie:** Punkty kontrolne mogą sterować kształtem gładkiego fragmentu twarzy, ubrania lub innej powierzchni organicznej. Przesunięcie punktu deformuje cały płat.

**Co powiedzieć:** Podobny zamysł kontroli kształtu spotyka się w modelowaniu 3D, ale nie każda deformacja w programach Blender, Maya czy 3ds Max korzysta z płatów Béziera. Stosuje się także siatki wielokątów, subdivision i powierzchnie NURBS.

**Demonstracja:** Przeciągnąć punkt kontrolny wypukłego płata i pokazać zmianę gładkiego kształtu. To schemat fragmentu powierzchni, nie model gotowej postaci.

### Slajd 26. Gry: powierzchnie i teselacja — 0 min 50 s

**Nowy slajd — poza skryptem.**

**Na slajdzie:** Niektóre silniki stosowały płaty Béziera do krzywoliniowych elementów otoczenia, np. łuków i rur. Płat można próbkować do siatki trójkątów o różnej gęstości.

**Co powiedzieć:** W zależności od implementacji poziom szczegółów może zmieniać się wraz z odległością od kamery lub rozmiarem obiektu na ekranie. Teselacja jest ogólną techniką i nie wymaga płatów Béziera; nie należy zakładać, że każdy silnik wykonuje ją automatycznie na GPU.

**Demonstracja:** Zmienić liczbę trójkątów suwakiem. Diagram pokazuje podział równomierny, nie automatyczny system LOD.

### Slajd 27. Grafika 2D: siatki gradientowe — 0 min 50 s

**Nowy slajd — poza skryptem.**

**Na slajdzie:** Siatki gradientowe umożliwiają płynne cieniowanie obiektów wektorowych. Ich węzły sterują geometrią i wartościami koloru; narzędzia tego rodzaju występują m.in. w Illustratorze i Inkscape.

**Co powiedzieć:** Implementacje mogą stosować różne typy płatów, np. płaty Coonsa, zamiast klasycznych tensorowych płatów Béziera. To pokrewne zastosowanie interpolacji i krzywych, a nie twierdzenie, że każdy gradient mesh jest płatem Béziera.

**Demonstracja:** Zmieniać jasność wyróżnionego punktu w schemacie interpolacji Bernsteina. To ilustracja idei, nie kopia algorytmu konkretnego edytora.

### Slajd 28. Oświetlenie: normalna w praktyce — 1 min

**Nowy slajd — poza skryptem.**

**Na slajdzie:** Prosty model rozproszenia Lamberta:

$$
I_d=k_d I_{\text{źródła}}\max(0,\mathbf{N}\cdot\mathbf{L}).
$$

**Co powiedzieć:** $\mathbf{N}$ to jednostkowa normalna, a $\mathbf{L}$ — jednostkowy kierunek do światła. Iloczyn skalarny zależy od kąta padania światła. W przykładzie do składowej rozproszonej dodano stałe oświetlenie otoczenia.

**Demonstracja:** Obrócić kierunek światła suwakiem i obserwować zmianę jasności powierzchni.

### Slajd 29. Teksturowanie: współrzędne $u$ i $v$ — 1 min

**Nowy slajd — poza skryptem.**

**Na slajdzie:** Przykładowe przypisanie współrzędnych tekstury:

$$
\mathbf{T}(u,v)=(u,v).
$$

**Co powiedzieć:** Współrzędne parametryczne mogą wskazywać miejsce na obrazie lub wzorze 2D. Szachownica pozwala zauważyć rozciągnięcia; przy wielu płatach trzeba też uważać na szwy tekstury. Mapowanie tekstury nie musi być identyczne z parametrami płata.

**Demonstracja:** Zmieniać liczbę pól proceduralnej szachownicy i obracać powierzchnię.

### Slajd 30. Co warto zapamiętać? — 1 min 50 s

**Na slajdzie:**
1. Dwa parametry i siatka punktów kontrolnych.
2. Wagi są iloczynami wielomianów Bernsteina.
3. Pochodne dają styczne i normalną.
4. Siatka kontrolna nie jest siatką trójkątów.
5. $C^0$, $C^1$ i $G^1$ opisują różne warunki na złączu.
6. Geometria płata znajduje zastosowanie w modelowaniu, oświetleniu i teksturowaniu.

**Co powiedzieć:** Podsumować drogę od wzoru przez normalne i teselację do renderowania. Dodatkowe pytania zaplanować po prezentacji.

**Demonstracja:** Powrócić do ogólnego widoku płata i wskazać jego punkty kontrolne.

## Źródła i przygotowanie

- Skrypt wejściowy: *Płaty Béziera — pełny skrypt prezentacji na około 40 minut*, PDF przekazany do tego zadania. Slajdy 1–22 zachowują jego kolejność, z oznaczeniami $m$ i $n$ zgodnymi ze skryptem.
- Przemysław Kiciak, *Podstawy modelowania krzywych i powierzchni. Zastosowania w grafice komputerowej*, Wydawnictwo Naukowe PWN. [Strona książki](https://ksiegarnia.pwn.pl/Podstawy-modelowania-krzywych-i-powierzchni,775957528,p.html). Dopisać rok i strony używanego wydania.
- Patrikalakis, Maekawa, Cho, [Bézier surfaces — MIT Hyperbook](https://web.mit.edu/hyperbook/Patrikalakis-Maekawa-Cho/node14.html).
- Khronos, [Tessellation — OpenGL Wiki](https://wikis.khronos.org/opengl/Tessellation).
- University of Utah, [Utah Teapot](https://graphics.cs.utah.edu/teapot/).
- Blender Manual, [Surface Structure](https://docs.blender.org/manual/en/4.5/modeling/surfaces/structure.html) i [Introduction to Surfaces](https://docs.blender.org/manual/en/4.2/modeling/surfaces/introduction.html).
- Inkscape Wiki, [Mesh Gradients](https://wiki.inkscape.org/wiki/Mesh_Gradients).
- Game Developer, [Curved Surfaces Using Bézier Patches](https://www.gamedeveloper.com/programming/curved-surfaces-using-b-zier-patches).

Nowe slajdy 23–29 mają własne skrócone wskazówki powyżej i w notatkach prezentacji; nie występują w istniejącym skrypcie PDF. Otworzyć plik HTML w przeglądarce; działa bez internetu, z wyjątkiem linków do źródeł. Przygotować dodatkowe 3–5 minut na pytania, jeśli pozwala harmonogram.
