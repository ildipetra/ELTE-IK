# Numerikus módszerek 1 · A 2. ZH első feladata

A hat mellékelt ZH **1. feladatának** teljes megoldása, a hozzájuk szükséges elmélettel. Elsőként a 2025. decemberi, négyrészes feladat szerepel.

| Feladatlap | Az 1. feladat típusa | A döntő lépés |
|---|---|---|
| 2025. december 1. | Bal oldali szorzással képzett norma, ekvivalencia, illeszkedés | $A=T^{-1}(TA)$ miatt az új norma felülről korlátozza az eredetit. |
| 2024. december 12. | Hasonlósággal képzett norma, ortogonális eset | A szorzatnál $T^{-1}T=I$. Az ortogonális mátrix megőrzi a 2-es normát. |
| 2025. május 14. | Két norma összege, indukáltság | A szorzat becslésében a vegyes tagok nemnegatívak. Az egységmátrix normája legalább $2$. |
| 2021. december 3. | Szimmetrikus mátrixok szorzatának 2-es normája | $(AB)^T=BA$, és a 2-es norma transzponáláskor megmarad. |
| 2020. december 1. | Vektornorma külső szorzatból, illeszkedés | $xa^T$ egy oszlopa $a_jx$. Szorzáskor $(Ax)a^T=A(xa^T)$. |
| 2024. május 15. | Paraméteres $2\times2$-es kondíciószám | Számold ki $A$ és $A^{-1}$ legnagyobb abszolút oszlopösszegét. |

## Az 1. feladatokhoz szükséges elmélet

### Norma igazolása

Vektornormánál az első négy sort kell igazolni. Mátrixnormánál mind az ötöt.

| Tulajdonság | Mit kell megmutatni? |
|---|---|
| Nemnegativitás | $N(z)\ge 0$. |
| Csak a nullán nulla | $N(z)=0\iff z=0$. Új kifejezésnél az „$\Rightarrow$” irányhoz gyakran az invertálhatóságot kell használni. |
| Abszolút homogenitás | $N(\alpha z)=\lvert\alpha\rvert N(z)$ minden valós $\alpha$-ra. |
| Háromszög-egyenlőtlenség | $N(z+w)\le N(z)+N(w)$. |
| Szubmultiplikativitás | $N(AB)\le N(A)N(B)$ minden megfelelő $A,B$ mátrixra. |

**Lineáris leképezéses módszer.** Ha $\Phi$ lineáris és injektív, $N(z)=s\|\Phi(z)\|$ pedig $s>0$-val adott, akkor az első négy axióma teljesül. A homogenitás és a háromszög-egyenlőtlenség azért öröklődik, mert $\Phi(\alpha z)=\alpha\Phi(z)$ és $\Phi(z+w)=\Phi(z)+\Phi(w)$. Az injektivitás adja $\Phi(z)=0\Rightarrow z=0$-t. Mátrixnormánál a szorzásra külön számolás kell.

**Irány az ötödik axiómához.** Ha $\Phi(AB)=\Phi(A)\Phi(B)$, közvetlenül használd az eredeti norma szorzategyenlőtlenségét. Ha $\Phi(AB)=\Phi(A)B$, előbb becsüld $\|B\|$-t az új normával. Ha két norma összege adott, az egyes normákra kapott becslést add össze, majd a nemnegatív vegyes tagokkal egészítsd ki.

*Tananyag NM1_ea06.pdf, 5., 16., 20–25. o. · gyakorlat_7.pdf, 9., 14–16. o.*

### Ekvivalens, illeszkedő és indukált normák

**Ekvivalencia.** Két norma ekvivalens, ha vannak a bemenettől független $c_1,c_2>0$ konstansok, amelyekkel
$$
c_1\|z\|_a\le\|z\|_b\le c_2\|z\|_a
$$
minden $z$-re teljesül. Az alsó becsléshez az eredeti bemenetet fejezd ki az új normában szereplő mátrixból. A felsőhöz bontsd szét a szorzat normáját.

**Illeszkedés.** Egy mátrixnorma és egy vektornorma illeszkedik, ha minden $A,x$-re
$$
\|Ax\|_v\le\|A\|\|x\|_v.
$$
Ha egy másik mátrixnorma az előbbit minden $A$-ra felülről becsüli, az új normával is teljesül ugyanez a lánc. A külső szorzatos feladatban közvetlenül az eredeti mátrixnorma szubmultiplikativitását használjuk.

**Indukált norma.** Egy adott $\|\,\cdot\,\|_v$ vektornorma által indukált mátrixnorma
$$
\|A\|_{\mathrm{ind},v}=\max_{x\ne0}\frac{\|Ax\|_v}{\|x\|_v}
=\max_{\|x\|_v=1}\|Ax\|_v.
$$
Ez a legkisebb szám, amely az adott $A$-ra biztosítja az illeszkedési egyenlőtlenséget. $A=I$ esetén minden hányados $1$, ezért **indukált normára $\|I\|=1$**. Bármely mátrixnormára $\|I\|\ge1$, mert $0<\|I\|=\|I^2\|\le\|I\|^2$. A $\|I\|>1$ érték elegendő kizárni az indukáltságot.

*Tananyag NM1_ea06.pdf, 12., 20–26., 37. o. · gyakorlat_7.pdf, 14–16. o.*

### A szükséges normaképletek

| Mennyiség | Számolás vagy felhasználás |
|---|---|
| Vektor 2-es normája | $\lVert x\rVert_2=\sqrt{x^Tx}$. |
| Mátrix 1-es normája | $\lVert A\rVert_1=\max_j\sum_i\lvert a_{ij}\rvert$, a legnagyobb abszolút **oszlopösszeg**. |
| Mátrix 2-es normája | $\lVert A\rVert_2=\sqrt{\lambda_{\max}(A^TA)}$. |
| Kondíciószám | $\operatorname{cond}(A)=\lVert A\rVert\lVert A^{-1}\rVert$ invertálható $A$-ra, ugyanabban a mátrixnormában. |

Az oszlopnorma képletének gyors indoklása
$$
\|Ax\|_1\le\sum_j|x_j|\sum_i|a_{ij}|\le\left(\max_j\sum_i|a_{ij}|\right)\|x\|_1.
$$
Ha $j_*$ egy maximális oszlop indexe, $x=e_{j_*}$-gal az egyenlőség teljesül, hiszen $Ae_{j_*}$ maga az az oszlop.

Ha $Q$ ortogonális, akkor $Q^{-1}=Q^T$ és $\|Qx\|_2^2=x^TQ^TQx=x^Tx$. Innen $\|Q\|_2=\|Q^{-1}\|_2=1$. Bal oldali szorzásnál $\|QAx\|_2=\|Ax\|_2$. Jobb oldali szorzásnál a $y=Qx$ csere az egységgömböt önmagára képezi, ezért az egységgömbön vett maximum ugyanaz. Így
$$
\|QA\|_2=\|AQ\|_2=\|A\|_2.
$$

*Tananyag NM1_ea06.pdf, 4., 7., 24., 26–31., 39. o. · NM1_ea07.pdf, 4–5. o. · gyakorlat_7.pdf, 14–16. o. · Példatár, 3.2.2–3.2.3.*

## 2025. december 1. · 1. feladat · 10 pont

Adott egy tetszőleges $\|\,\cdot\,\|$ mátrixnorma és egy invertálható $T$. Legyen
$$
N(A)=\|A\|_T=\|T^{-1}\|\cdot\|TA\|.
$$
Igazold, hogy $N$ mátrixnorma, ekvivalens az eredetivel, örökli az eredeti norma illeszkedését, és $\operatorname{cond}(T)=1$ esetén határozd meg a két norma kapcsolatát. Legyen $s=\|T^{-1}\|>0$.

### (a) Mátrixnorma

**Az első négy axióma**

1. $N(A)=s\|TA\|\ge0$.
2. $N(A)=0\iff TA=0\iff A=0$. Az első ekvivalencia $s>0$-ból adódik, a másodikhoz balról szorozz $T^{-1}$-gyel.
3. $N(\alpha A)=s\|T(\alpha A)\|=s\|\alpha TA\|=|\alpha|N(A)$.
4. $N(A+B)=s\|TA+TB\|\le s\|TA\|+s\|TB\|=N(A)+N(B)$.

**Az ötödik axióma két sorban.** Minden $X$ mátrixra
$$
\|X\|=\|T^{-1}(TX)\|\le\|T^{-1}\|\,\|TX\|=N(X).
$$
A szorzás társíthatósága és az eredeti norma szubmultiplikativitása miatt
$$
N(AB)=s\|(TA)B\|\le s\|TA\|\,\|B\|=N(A)\|B\|\le N(A)N(B).
$$

**Közvetlen szorzatbecslés.** Írd fel $TAB=(TA)T^{-1}(TB)$-t. Ekkor
$$
N(AB)=s\|(TA)T^{-1}(TB)\|
\le s^2\|TA\|\,\|TB\|=N(A)N(B).
$$
A középen álló $T^{-1}$ adja a második $s$ szorzót.

### (b) Ekvivalencia

Az $A=T^{-1}(TA)$ visszaírás megadja az alsó becslést. Felfelé
$$
N(A)=s\|TA\|\le s\|T\|\|A\|=\operatorname{cond}(T)\|A\|.
$$
A két becslés együtt adja az ekvivalenciát.
$$
\boxed{\|A\|\le\|A\|_T\le\operatorname{cond}(T)\|A\|\quad\text{minden }A\text{-ra}.}
$$
A konstansok $c_1=1$ és $c_2=\operatorname{cond}(T)$. Mindkettő pozitív és $A$-tól független.

### (c) Illeszkedés

A feladat feltétele $\|Ax\|_v\le\|A\|\|x\|_v$. A (b) alsó becslése ezt közvetlenül továbbviszi.
$$
\|Ax\|_v\le\|A\|\|x\|_v\le\|A\|_T\|x\|_v.
$$
Ugyanaz a vektornorma szerepel a láncban végig. Ez a kért illeszkedés.

Másik felírás ugyanahhoz az eredményhez
$$
\|Ax\|_v=\|T^{-1}(TAx)\|_v
\le\|T^{-1}\|\,\|TAx\|_v
\le\|T^{-1}\|\,\|TA\|\,\|x\|_v.
$$
Itt az eredeti illeszkedést kétszer alkalmaztuk, először a $T^{-1}$-re, aztán a $TA$-ra.

### (d) A kondíciószám értéke egy

A (b) becslésben $\operatorname{cond}(T)=1$ mellett a két korlát egybeesik.
$$
\|A\|\le\|A\|_T\le\|A\|.
$$
Tehát $\boxed{\|A\|_T=\|A\|\text{ minden }A\text{-ra}}$.

**Vizsgán felidézhető sorrend.** Négy axióma → visszaírás $X=T^{-1}(TX)$ → szorzatbecslés → kétoldali korlát → illeszkedési lánc → behelyettesítés $\operatorname{cond}(T)=1$-gyel.

*Feladat zh2_20251201.pdf, 1. o., 1(a–d). Tananyag NM1_ea06.pdf, 12., 16., 25. o. · NM1_ea07.pdf, 4–5. o.*

## 2024. december 12. · 1. feladat · 8 pont

Adott egy tetszőleges mátrixnorma és egy invertálható $T$. Most a norma definíciója
$$
N(A)=\|A\|_T=\|TAT^{-1}\|.
$$
Az (a) rész a mátrixnorma igazolását kéri. A (b) részben $T$ ortogonális, az alapnorma pedig a 2-es mátrixnorma.

### (a) Mátrixnorma a hasonlósági transzformációból

1. $N(A)=\|TAT^{-1}\|\ge 0$.
2. $N(A)=0\iff TAT^{-1}=0\iff A=0$. A visszanyeréshez balról $T^{-1}$-gyel, jobbról $T$-vel szorozz.
3. $N(\alpha A)=\|\alpha TAT^{-1}\|=|\alpha|N(A)$.
4. $N(A+B)=\|TAT^{-1}+TBT^{-1}\|\le N(A)+N(B)$.
5. $(TAT^{-1})(TBT^{-1})=TA(T^{-1}T)BT^{-1}=TABT^{-1}$. Így
   $$
   N(AB)=\|(TAT^{-1})(TBT^{-1})\|\le N(A)N(B).
   $$

Rövid szerkezeti indoklás az első négy pontra, hogy $A\mapsto TAT^{-1}$ lineáris és injektív. Az ötödikhez mutasd meg külön a fenti $T^{-1}T$-s azonosságot.

### (b) Ortogonális $T$ esetén három megoldási út

**Normabecsléssel.** Mivel $\|T\|_2=\|T^{-1}\|_2=1$,
$$
\|TAT^{-1}\|_2\le\|T\|_2\|A\|_2\|T^{-1}\|_2=\|A\|_2.
$$
A másik irányhoz $A=T^{-1}(TAT^{-1})T$, így $\|A\|_2\le\|TAT^{-1}\|_2$. Ebből $\boxed{\|A\|_T=\|A\|_2}$.

**Az indukált norma definíciójával.** A $y=T^{-1}x$ helyettesítés az egységvektorokat kölcsönösen megfelelteti, és $T$ hosszmegőrző.
$$
\|TAT^{-1}\|_2=\max_{\|x\|_2=1}\|TA(T^{-1}x)\|_2
=\max_{\|y\|_2=1}\|Ay\|_2=\|A\|_2.
$$

**Sajátértékkel.** Ha $C=TAT^T$, akkor
$$
C^TC=(TA^TT^T)(TAT^T)=T(A^TA)T^T.
$$
Ez $A^TA$-hoz hasonló, így a legnagyobb sajátértékük azonos. Vedd a négyzetgyököt a két 2-es normához.

**A két decemberi feladat jelölése.** 2024-ben a $T^{-1}$ a mátrixszorzat része, ezért két transzformált mátrix szorzásakor $T^{-1}T=I$ keletkezik. 2025-ben $\|T^{-1}\|$ skalár, ezért az $A=T^{-1}(TA)$ visszaírás a legegyszerűbb kiindulás.

*Feladat zh2_20241212.pdf, 1. o., 1(a–b). Tananyag NM1_ea06.pdf, 16., 24., 26., 39. o. · gyakorlat_7.pdf, 15–16. o.*

## 2025. május 14. · 1. feladat · 8 pont

Adott két tetszőleges mátrixnorma. Legyen $\|A\|_c=\|A\|_a+\|A\|_b$. Az (a) rész a mátrixnorma, a (b) rész az indukáltság kizárásának bizonyítását kéri.

### (a) Az összeg mátrixnorma · 5 pont

1. **Nemnegativitás.** $\|A\|_a+\|A\|_b\ge0$.
2. **Csak a nullán nulla.** A két nemnegatív tag összege pontosan akkor nulla, ha mindkét tag nulla. Bármelyik tag nullaságából következik $A=0$, és a nullmátrixnál tényleg mindkettő nulla.
3. **Homogenitás.** $\|\alpha A\|_c=|\alpha|\|A\|_a+|\alpha|\|A\|_b=|\alpha|\|A\|_c$.
4. **Háromszög-egyenlőtlenség.** $\|A+B\|_c\le\|A\|_a+\|B\|_a+\|A\|_b+\|B\|_b=\|A\|_c+\|B\|_c$.
5. **Szubmultiplikativitás.**
   $$
   \begin{aligned}
   \|AB\|_c
   &\le\|A\|_a\|B\|_a+\|A\|_b\|B\|_b\\
   &\le(\|A\|_a+\|A\|_b)(\|B\|_a+\|B\|_b)
   =\|A\|_c\|B\|_c.
   \end{aligned}
   $$
   A második egyenlőtlenségben $\|A\|_a\|B\|_b$ és $\|A\|_b\|B\|_a$ a hozzáadott, nemnegatív tagok.

### (b) Az összegnormát nem indukálja vektornorma · 3 pont

1. Bármely mátrixnormára $0<\|I\|=\|I^2\|\le\|I\|^2$. Oszd el $\|I\|$-vel. Így $\|I\|_a\ge1$ és $\|I\|_b\ge1$.
2. $\|I\|_c=\|I\|_a+\|I\|_b\ge2$.
3. Indukált normára $\|I\|_{\mathrm{ind},v}=\max_{x\ne0}\|Ix\|_v/\|x\|_v=1$. Az összegnorma legalább $2$-es értéke ellentmond ennek.

*Feladat zh2_20250514.pdf, 1. o., 1(a–b). Tananyag NM1_ea06.pdf, 16., 20–24., 37. o. · gyakorlat_7.pdf, 14. o.*

## 2021. december 3. · 1. feladat · 4 pont

$A$ és $B$ szimmetrikus, invertálható mátrixok. Igazold, hogy $\|AB\|_2=\|BA\|_2$.

### Rövid megoldás transzponálással

$(AB)^T=B^TA^T=BA$. A 2-es mátrixnorma transzponáláskor megmarad, ezért
$$
\boxed{\|AB\|_2=\|(AB)^T\|_2=\|BA\|_2.}
$$

### A transzponálási azonosság igazolása sajátértékekkel

Legyen $C=AB$. Mivel $C$ invertálható,
$$
C(C^TC)C^{-1}=CC^T.
$$
A két mátrix hasonló, ezért azonos a legnagyobb sajátértékük. Mindkettő szimmetrikus és pozitív szemidefinit. A 2-es norma képletéből
$$
\|C\|_2^2=\lambda_{\max}(C^TC)=\lambda_{\max}(CC^T)=\|C^T\|_2^2.
$$
A két norma nemnegatív, ezért négyzetgyököt vonhatsz. A dolgozatban ez a számolás megindokolja a rövid megoldás mögötti azonosságot.

### Vektoros igazolás Cauchy–Schwarz-egyenlőtlenséggel

Minden $z$-re $\|z\|_2=\max_{\|u\|_2=1}|u^Tz|$. A felső korlátot Cauchy–Schwarz adja, a maximumot $z\ne0$ esetén $u=z/\|z\|_2$ éri el. Innen
$$
\begin{aligned}
\|C\|_2
&=\max_{\|x\|_2=1}\max_{\|u\|_2=1}|u^TCx|\\
&=\max_{\|u\|_2=1}\max_{\|x\|_2=1}|x^TC^Tu|
=\|C^T\|_2.
\end{aligned}
$$
Mindkét maximum ugyanazt az egységvektorpár-halmazt járja be. A szimmetria az $(AB)^T=BA$ azonosításhoz kell. Ez a levezetés a transzponálási azonosságot akár szinguláris $C$-re is megadja.

*Feladat zh2-2021-12-03.pdf, 1. o., 1. feladat. Tananyag NM1_ea06.pdf, 7., 24., 26–31. o. · gyakorlat_8.pdf, 7–8. o. · Példatár, 3.2.2–3.2.3.*

## 2020. december 1. · 1. feladat · 5 pont

Adott egy mátrixnorma és egy olyan $a\in\mathbb R^n$ vektor, amelynek minden koordinátája nem nulla. Igazold, hogy $n(x)=\|xa^T\|$ vektornorma, és illeszkedik az adott mátrixnormához.

### Vektornorma

Az $xa^T$ egy $n\times n$-es mátrix, az $ij$-edik eleme $x_i a_j$. A $j$-edik oszlopa $a_jx$.

1. $n(x)=\|xa^T\|\ge0$ az alapnorma miatt.
2. Ha $n(x)=0$, akkor $xa^T=0$. Válassz egy $j$-t, amelyre $a_j\ne0$. Az $a_jx$ oszlop is nulla, így $x=0$. Ha $x=0$, akkor $xa^T=0$ és $n(x)=0$. Az axiómához egyetlen nemzérus $a_j$ elegendő.
3. $n(\alpha x)=\|(\alpha x)a^T\|=\|\alpha(xa^T)\|=|\alpha|n(x)$.
4. $n(x+y)=\|(x+y)a^T\|=\|xa^T+ya^T\|\le n(x)+n(y)$.

**Másik megoldás a nullára.** $(xa^T)a=x(a^Ta)=\|a\|_2^2x$. Ha $xa^T=0$ és $a\ne0$, akkor a bal oldal nulla, a jobb oldalon pedig a $\|a\|_2^2$ pozitív skalár. Tehát $x=0$. Ezzel közvetlenül megmutattad az $x\mapsto xa^T$ leképezés injektivitását.

### Illeszkedés

Az illeszkedésben $n(Ax)$-et kell becsülni. A szorzás társíthatósága kiemeli $A$-t a mátrixnormán belül.
$$
n(Ax)=\|(Ax)a^T\|=\|A(xa^T)\|\le\|A\|\,\|xa^T\|=\|A\|\,n(x).
$$
Ez minden $A$ és $x$ mellett teljesül.

*Feladat zh2-2020-12-01.pdf, 1. o., 1. feladat. Tananyag NM1_ea06.pdf, 5., 16., 25. o.*

## 2024. május 15. · 1. feladat · 5 pont

Legyen $x>y>0$ és $A=\begin{pmatrix}x&y\\y&x\end{pmatrix}$. Az (a) részben $\operatorname{cond}_1(A)$-t kell kiszámítani, a (b) részben megadni, mikor nagy az érzékenység.

### (a) Inverz és 1-es mátrixnormák · 4 pont

1. **Invertálhatóság.** $\det A=x^2-y^2=(x-y)(x+y)>0$.
2. **Inverz.**
   $$
   A^{-1}=\frac1{x^2-y^2}\begin{pmatrix}x&-y\\-y&x\end{pmatrix}.
   $$
3. **Két norma.** Mindkét oszlop abszolút összege azonos az egyes mátrixokon belül. Így
   $$
   \|A\|_1=x+y,\qquad
   \|A^{-1}\|_1=\frac{x+y}{x^2-y^2}=\frac1{x-y}.
   $$
   Az inverz mellékátlóján $-y$ áll, az oszlopösszegbe $|-y|=y$ kerül.
4. **Szorzat.** $\boxed{\operatorname{cond}_1(A)=(x+y)/(x-y)}$.

**Gyors inverzképzés ennél az alaknál.** A mellékátló előjelét fordítsd meg. Ekkor $A\begin{pmatrix}x&-y\\-y&x\end{pmatrix}=(x^2-y^2)I$, ami ellenőrzi a 2. sort. A normák élessége sajátvektorokkal is ellenőrizhető. $A(1,1)^T=(x+y)(1,1)^T$, és $A^{-1}(1,-1)^T=(x-y)^{-1}(1,-1)^T$. Az oszlopnorma felső korlátja ezekkel az irányokkal tényleg elérhető.

### (b) Milyen $x,y$ esetén várható nagy érzékenység? · 1 pont

$$
\operatorname{cond}_1(A)=\frac{1+y/x}{1-y/x}=1+\frac{2y}{x-y}.
$$
Nagy, ha **$y/x$ alulról közel van $1$-hez**, vagyis az $x-y$ különbség kicsi az $x+y$ összeghez viszonyítva. Ekkor a mátrix közel kerül a szinguláris $x=y$ esethez. Közös pozitív skálázáskor a hányados változatlan. Például $x=101$ és $y=100$ mellett a kondíciószám $201$. $x=2$ és $y=1$ mellett a különbség szintén $1$, a kondíciószám $3$.

**Mit jelent a nagy érték a feladatban?** Ha $Au=b$, és csak $b$ változik, az előadás becslése
$$
\frac{\|\Delta u\|_1}{\|u\|_1}
\le \operatorname{cond}_1(A)\frac{\|\Delta b\|_1}{\|b\|_1}.
$$
Kedvezőtlen perturbáció esetén a relatív megoldáshiba sokszorosa lehet a relatív adathibának. Ennél a konkrét mátrixnál az erősítés elérhető. Válassz $u=(1,1)^T$, $b=Au=(x+y)(1,1)^T$ és $\Delta b=\eta(1,-1)^T$, ahol $\eta\ne0$. Ekkor $\Delta u=\eta(1,-1)^T/(x-y)$. A két relatív hiba rendre $|\eta|/(x-y)$ és $|\eta|/(x+y)$, a hányadosuk pedig pontosan $\operatorname{cond}_1(A)$.

*Feladat zh2_20240515.pdf, 1. o., 1(a–b). Tananyag NM1_ea06.pdf, 26–28. o. · NM1_ea07.pdf, 4–6., 8–13. o. · gyakorlat_8.pdf, 2–3. o. · Példatár, 2.2.2. és 3.2.3.*

## Ellenőrzés az 1. feladat beadása előtt

- **Normaigazolás.** Leírtad mind a négy alapaxiómát és mátrixnormánál a szorzategyenlőtlenséget is. A nullára vonatkozó állítás mindkét irányban világos.
- **Transzformáció.** Ellenőrizted, hogy $T^{-1}$ a szorzaton belül van-e, vagy $\|T^{-1}\|$ önálló skalár.
- **Ekvivalencia és illeszkedés.** Kétoldali, $A$-tól független korlátot adtál, az illeszkedésben pedig ugyanaz a vektornorma áll mindkét oldalon.
- **Indukáltság.** Felírtad, miért $1$ az egységmátrix indukált normája, és mi az egységmátrix értéke a vizsgált normában.
- **Spektrálnorma.** Szorzat transzponálásakor megfordítottad a tényezők sorrendjét. Ortogonális invarianciánál két irányt igazoltál, vagy közvetlen egyenlőséget vezettél le.
- **Kondíciószám.** Megmutattad, hogy az inverz létezik, azonos normában számoltad a két tényezőt, és a nagy érzékenységet $y/x$ alapján fogalmaztad meg.
