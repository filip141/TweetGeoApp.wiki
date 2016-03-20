## _skrypt Tweego_

Pobiera aktualne tweety i zapisuje do bazy danych MongoDb.<br>
Do tego celu wykorzystywane jest Tweeter API, jednak pozwala ono tylko<br>
na pobierania wiadomości filtrowanych na podstawie max do 400 słów kluczowych.<br>
Filtracja odbywa się na podstawie najczęściej występujących polskich słów, które<br>
są zapisane w pliku _langfile_name_.<br>
Dane dotyczące ścieżki do pliku oraz adresu bazy danych są zamieszczone w <br>
pliku z konfiguracją settings.py<br>