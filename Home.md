### Odradjeno:
__________________________________________________________________________
NN:
Mreza konstruisana.

GUI:
Postavljena osnova za dalji razvitak GUI-ja.
Ucitavanje slike radi i slika se prikazuje u "label"-u u donjem levom uglu.


### Sledeci koraci:
__________________________________________________________________________
NN: 
Treniranje mreze i u skladu sa rezultatima, odredjivanje daljih koraka.

GUI:
Implementacija filtera i doterivanje izgleda GUI-ja.

__________________________________________________________________________

![GUI screenshot 1](https://i.imgur.com/jyd7VQK.png)

__________________________________________________________________________

Slika na ulazu:

![Ulaz](https://i.imgur.com/NvRl7k9.jpg)

Slika na izlazu:

![Izlaz](https://i.imgur.com/36IHHIw.png)

Zakljucak: Ni jedna od isprobanih fukcija gubitka nije u stanju da opise slicnost izmedju dve slike.
Ideja: Odkompresovanu sliku i orginalnu sliku porediti u Siamese mrezi i njihovu razlicitost posmatrati kao gresku.