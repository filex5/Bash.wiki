Welcome to the Bash wiki!

Prosty online ktory
Utworzyć katalogi 00-99 (czyli 00, 01, 02, 03...).
W każdym powyższym katalogu podkatalogi 0-9 (0, 1, 2, 3 itd).) W każdym powyższym xx/y/ utworzyć plik o nazwie xx_y.ini, czyli 00/1/00_1.ini, 54/6/54_6.ini itp itd.
Do każdego pliku dopisać:
`
klucz1=wartosc1
kluczXX=wartoscY (czyli dla pliku 54/6/54_6.ini ma być: klucz54=wartosc6)
klucz3=wartosc3
`
````bash
for i in {00..99}; do for j in {0..9}; do mkdir "$i"; mkdir "$i/$j"; printf "klucz1=wartosc1\nklucz$i=wartosc$j\nklucz3=wartosc3" > "./$i/$j/${i}_${j}.ini"; done; done
````
zakomentowanie 2 kolumny w plikach 5_.ini
````bash
find . -maxdepth 3 -type f -name '*_5.ini' -exec sed -i '2s/^/# /' {} \;
````
wywalenie plikow gdzie zakomentowana jest linia 2
````bash
zmianna1=$(grep "#" */*/*.ini | awk '{ print $1 }' | sed 's/:#//'); for i in $zmianna1; do rm $i; done
````
