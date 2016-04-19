#  FAI ##(An1,Sem2)

##Huffman coding

Din ce am citit pe curs, putem imparti in 2 acest tip de encoding:
1. Numere normale (tot peste A)
2. Peste alfabetul A;

Nu e foarte bine facuta categorizarea, dar merge...
1. 
Scopul: Fiecarei litere ii este atribuita un anumit cod binar;
A = considerata multimea alfabetului = {a,b,c..}; pi(x) = probabilitatea de a aparea litera 'x'
Teoretic, ai o probabilitate de a aparea o anumita litera: Ex: pi(a)=0,4 etc
Probabilitatile sunt in total =1.
Apoi, se face un arbore binar (heap), unde radacina este 1, apoi fii sunt alcatuiti din suma dintre cel mai mare procent (0,4 de ex) si restul (0,6). Acelasi procedeu se aplica in continuare, pana se epuizeaza literele.

##Exemplu:
Fie A={a,b,c,d,e,f}
iar pi={0,4, 0,2, 0,1, 0,1 ,0,1, 0,1}

Atunci arborele va arata astfel:        
1=0,6+0,4, unde 0,4:0, 0,6:1
0,6=0,4+0,2, unde 0,2: 0 , 0,4:1
0,4=0,2+0,2, unde 0,2: 0, 0,2: 1
0,2=0,1+0,1 same as above
##dar: 0,4=a => a=0
0,6=b+c+d+e+f
0,6=0,4+0,2 => b=10 (b=0,2)
0,4=0,2+0,2 => primul 0,2: e,f ; al 2-lea 0,2: c,d
e=0,1 => e=1111
f=0,1 => f=1110
c=0,1 => c=1101
d=0,1 => d=1100

Cam asta ar fi.
Uhm, revin cu un lucru, aparent era un exemplu destul de ciudat, ce trb sa retinem: cel mai mare nr pe biti va fi litera cu procentul mai mic ##si ultima la alfabet (in randul acelor procente).
## Partea a 2-a

Aici probabilitatea de a aparea o litera 'x', x apartine lui A, este egala =1
Si noi vrem sa scriem un string in acest alfabet:

##Exemplu:
A={a,b,c,d}
string: dcd

Aici, arborele porneste de la frunze, adica cele 4 noduri alese, fiecare cu ##frecventa =1.
Apoi, nodul tata pentru fiecare pereche este suma ##frecventelor celor 2 noduri, cu alte cuvinte, 2.
Nodul tata va fi suma fiilor, adica 4.
Apoi, vom adauga prima litera: d
=> ca nodul d va avea 2
Inseamna ca nodul din partea dreapta va deveni si el 3, tatal astfel va fi 5
La fel se intampla si cu nodul c, intr-un final, tatal va fi 6
Ultimul nod de adaugat d, se procedeaza in 2 feluri: adaugi simplu, ca si mai sus, sau poti face astfel: frunzele de pe ultimul nivel, sunt cele mai mici noduri (a,b). Apoi, unchiul lor va fi cel de al 3-lea nod ca dimensiune (c=2), tatal fiind =4, unchiul nodului c este d, cel cu dimensiunea maxima, astfel tatal =7.

#Dupa inca o ora in care mi-am facut niste nervi..
Aparent, este destul de simplu sa calculam length(h), goal-ul nostru, adica lungimea medie a unui bite.
Pentru exemplul anterior...
A={a,b,c,d} cu pi(a(i))=(0,4;0,2;0,1;0,3)
apoi, procentele reprez si de cate ori apare litera respectiva:
=> A: 4, B: 2, C:1, D:3
Facem coada cu prioritate:
(1,C),(2,B),(3,D),(4,A)
aplicand Huffman tree, vom avea:
(3,CB),(3,D),(4,A)
(6,CBD),(4,A)
(10,CBDA)
Apoi, vom lua in ordine inversa, adica: A are 1 bite (e si cel mai mare) =>
A=0
D=10
B=110
C=111
=> Length(h)= 4*1 + 3*2 + 2*2 + 3*1 = 4+6+4+3=17
Impartim la lungimea lui CBDA (10) => Length(h)=17/10=1.7
(:
