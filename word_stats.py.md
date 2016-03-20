## skrypt word_stats

Zawiera obiekty oraz metody służące do wyznaczenia częstotliwości pojawiania się określonych wyrazów <br>
w określonych miastach.<br><br>

**Obiekt WordTokenizer**
Jego głównym zadaniem jest podzielenie zawartości tweeta na osobne słowa, uwzględniając strony internetowe,<br>
wspomnienia ( mentions ), hash tagi oraz numery<br><br>
W konstruktorze inicjalizuje on wartości określające wyrażenia regularne, na podstawie których wiadomości <br>
są dzielone na osobne wyrazy.<br>
_tokens_re, emoticon_re, undef_re, men_re, url_re_<br>

**metoda tokenize**- _tokenize(self, word)_<br>
Dzieli ciąg słów na osobne wyrazy<br>

**metoda preprocess** - _preprocess(self, s, lowercase=False, words_only=False)_<br>
Dzieli ciąg słów na osobne wyrazy z uwzględnieniem dodatkowych opcji, <br>
argument lowercase ustawiony na wartość True sprawia, że litery w słowach są zastępowane małymi<br>
argument words_only ustawiony na wartość Ture sprawia, że ciąg zwracany nei zawiera emoticon,<br>
stron internetowych,<br>
wspomnień ani innych nie rozpoznanych ciągów znaków<br><br>

**Obiekt WordStats**
Służy do zliczania wystąpień określonych słów dla zadanego zbioru tweetów<br><br>
**metoda word_counter** - _word_counter(self, json_base)_ <br>
argument json_base jest listą bądz innym iterowalnym obiektem zawierającym tweety.<br><br>

**Obiekt CityStats**

Celem tego modułu jest określanie jakie słowa występują z jaką częstotliwością w danym mieście.<br>

w kontruktorze tworzy on obiekt bazy danych oraz obiekt WordStats<br>

**metoda get_json_list** - _get_json_list( self, basename, city )_
zwraca zbiór tweetów dla określonego miasta<br>
atrybut city określa miasto dla którego mają być znalezione Tweety<br>
atrybut basename określa nazwę bazy danych przechowującej zbiór przeszukiwanych tweetów (zwykle=location)<br>

**metoda get_word_freq** - _get_word_freq(self, city)_<br>
Zwraca liczbę wystąpień danego słowa w jakimś określonym mieście,<br>
wartość zwracana jest określona jako słownik<br>

**metoda get_cities_list** - _get_cities_list(self, city_path)_<br>
Pobiera z pliku przechowującego zbiór miast Polski nazwy miast i zapisuje je w liście<br>

**metoda count_citywords** - _count_citywords(self, city_path="cities.txt")_<br>
Zwraca słownik zawierający miasta i odpowiadające im znalezione najpopularniejsze słowa.<br>