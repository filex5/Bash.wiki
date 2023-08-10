Welcome to the Bash wiki!

````bash
for i in {00..99}; do for j in {0..9}; do mkdir "$i"; mkdir "$i/$j"; printf "klucz1=wartosc1\nklucz$i=wartosc$j\nklucz3=wartosc3" > "./$i/$j/${i}_${j}.ini"; done; done
````
