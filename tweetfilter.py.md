## skrypt tweetfilter

Służy on do filtrowania tweetów na podstawie parametrów geolokalizacji oraz miasta użytkownika.<br>
Skrypt zawiera obiekt TweetFilter, umożliwia on sprawdzenie czy dany tweet posiada określony parametr, <br>
i nie jest on wartością zerową : "", [], {}<br><br>
**metoda filter** - _filter(self, atr="location", info_type="tweet", validate=True, save=True)_<br>
atrybut atr określa co będzie filtrowane, można go utożsamiać z kluczem w słowniku<br>
atrybut info_type określa czy obszarem naszego zainteresowania jest json-wiadomości ( określający wiadmość ),<br>
czy json określający użytkownika.<br>
atrybut validate odnosi się tylko do filtrowania na podstawie lokalizacji, sprawdza on czy <br>
określona lokalizacja jest rzeczywistym miastem i zamienia on jej wartość na dokładną nazwę miejscowości <br>
np. "ziomeczki z Gdańska", zostanie wyszukane i zastąpione przez "Gdańsk"<br>
atrybut save określa czy dane tweety ma być zapisany w osobnej bazie.<br>

**metoda validate_location** _alidate_location(self, pcity)_<br>
Służy do sprawdzenia czy nazwa miasta zadana jako argument funkcji znajduję się w pliku z <br>
nazwami miast Polski<br>

**metoda gen_statfile** _gen_statfile(self, match_num, atr, sfile=settings["statfile_name"])_<br>

Generuje plik z procentowymi wynikami wyszukiwania, lokalizacje pliku określa sfile domyślnie ustawione jako<br>
wartość z settings<br>