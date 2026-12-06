# Numerikus módszerek 1 · 2. ZH mesterjegyzet

A hat mellékelt 2. ZH és a ProgHF2 nyolc feladata alapján. A feladatlapok adják a lefedendő kérdéseket. A módszerek forrásai a 6–13. előadások, a 7–13. gyakorlatok és a Bozsik–Krebsz-féle *Numerikus módszerek példatár*. A ZH-adatokra az itt szereplő tananyagbeli eljárásokat alkalmaztam. A hivatkozásokban **EA** = előadás, **GY** = gyakorlat, **PT** = példatár. Az oldalszámok a PDF-ben számolt oldalak.

## Gyorskereső

| Ha ezt látod a feladatban | Ezt írd le először |
|---|---|
| „Mátrixnormát definiál” | Négy normaaxióma és külön a szubmultiplikativitás. |
| „Indukált-e?” | Indukált normára $\lVert I\rVert =1$. Ha a kapott érték más, kész az ellenpélda. |
| „Ekvivalensek”, „illeszkedik” | Kétoldali becslés pozitív konstansokkal, illetve $\lVert Ax\rVert_v\le\lVert A\rVert \lVert x\rVert_v$. |
| $\operatorname{cond}_1$ vagy $\operatorname{cond}_\infty$ | $A^{-1}$, majd maximális abszolút oszlopösszeg vagy sorösszeg mindkét mátrixra. |
| $\operatorname{cond}_2$, szimmetrikus $A$ | $\det(\lambda I-A)$ és a legnagyobb, illetve legkisebb **abszolút** sajátérték hányadosa. |
| Jacobi, Gauss–Seidel | Konkrét $B,c$, majd $\lVert B\rVert <1$, alkalmazható tétel vagy $\rho(B)<1$. |
| „Hány lépés?” | Ugyanabban a normában $q=\lVert B\rVert <1$ és $d=\lVert x^{(1)}-x^{(0)}\rVert$. Innen $q^k d/(1-q)<\varepsilon$. |
| „Pontosan mely paraméterekre?” | Minden sajátértékre $\lvert \lambda_i(B)\rvert <1$, a feltételek metszete. |
| „Melyik gyorsabb?” | $\rho(B)$-ket hasonlíts össze. Az egyik felső becslése is elég, ha kisebb a másik pontos spektrálsugaránál. |
| Részleges LU adott $J$-re | A $k$-adik sor/oszlop aktuális tiltott elemeit vedd ki, majd eliminálj. $Q=LU-A$. |
| „Egyetlen gyök” | Folytonosság, végponti előjelek, szigorú monotonitás. |
| „Minden $x_0$-ból konvergens” skaláris iteráció | $\varphi([a,b])\subseteq[a,b]$ és $\max_{[a,b]}\lvert \varphi'\rvert \le q<1$. |
| Monoton Newton | Írd fel $f',f''$ előjelét. Adj konkrét $x_0$-t, amelyre $f(x_0)f''(x_0)>0$. |

**Részpontokhoz** minden számításban legyen látható a képlet, a konkrét behelyettesítés és a következtetés. Ha a determináns nem jön ki elsőre, hagyd ott a helyesen felírt karakterisztikus polinomot vagy determinánst, és haladj a független alpontokkal. Ugyanahhoz az $A$-hoz a sajátértékeket egyszer számold ki, majd hivatkozz rájuk a kondíciószámnál és a Richardson-iterációnál.

## 1. Normák, bizonyítások, transzformációk

### 1.1 Alapképletek

| Norma | Vektor | Mátrix |
|---|---|---|
| 1-es | $\sum_i\lvert x_i\rvert$ | $\max_j\sum_i\lvert a_{ij}\rvert$ |
| 2-es | $\sqrt{x^Tx}$ | $\sqrt{\lambda_{\max}(A^TA)}$ |
| $\infty$-es | $\max_i\lvert x_i\rvert$ | $\max_i\sum_j\lvert a_{ij}\rvert$ |
| Frobenius | | $\sqrt{\sum_{i,j}\lvert a_{ij}\rvert^2}$ |

- A normaaxiómák $\|z\|\ge0$, $\|z\|=0\iff z=0$, $\|\alpha z\|=|\alpha|\|z\|$, $\|z+w\|\le\|z\|+\|w\|$. Mátrixoknál ehhez jön $\|AB\|\le\|A\|\|B\|$.
- Illeszkedés $\|Ax\|_v\le\|A\|\|x\|_v$. Az indukált norma ennek legkisebb lehetséges szorzója adott $A$ mellett, $\|A\|_{\mathrm{ind}}=\max_{x\ne0}\|Ax\|_v/\|x\|_v=\max_{\|x\|_v=1}\|Ax\|_v$.
- $\rho(A)=\max_i|\lambda_i(A)|\le\|A\|$ minden mátrixnormára. Valós szimmetrikus $A$ esetén $\|A\|_2=\rho(A)$. A komplex sajátérték modulusát is vedd figyelembe.
- Néhány gyors azonosság $\|A^T\|_1=\|A\|_\infty$, $\|A^T\|_2=\|A\|_2$. Az utóbbihoz invertálható $A$ esetén $A(A^TA)A^{-1}=AA^T$. Azonosak a sajátértékek, ezért a két spektrálnorma egyenlő.
- $A\ne0$ esetén $\|I\|\ge1$, mert $\|A\|=\|IA\|\le\|I\|\|A\|$. Indukált normánál pontosan $1$, mert $Ix=x$.

*Források EA06, 5–8., 16–38. o. · GY7, 8–17. o. · PT 3.2.2.*

### 1.2 A hat ZH normabizonyításaihoz használható vázak

**2020/1 · $n(x)=\|xa^T\|$.** Az előírt $a$ biztosan nemzérus. Ha $xa^T=0$, válassz egy $a_j\ne0$-t. A $j$-edik oszlop $a_jx=0$, tehát $x=0$. A pozitivitás az alapnormából, a homogenitás $\alpha xa^T=\alpha(xa^T)$-ból, a háromszög-egyenlőtlenség $(x+y)a^T=xa^T+ya^T$-ból következik. Illeszkedéshez
$$n(Ax)=\|(Ax)a^T\|=\|A(xa^T)\|\le\|A\|\,n(x).$$

**2021/1 · Szimmetrikus, invertálható $A,B$.** $(AB)^T=B^TA^T=BA$. Alkalmazd a transzponálási azonosságot $C=AB$-re. Közvetlenül is írható
$$C(C^TC)C^{-1}=CC^T,\qquad
\|AB\|_2^2=\rho(C^TC)=\rho(CC^T)=\|BA\|_2^2.$$

**2024. december/1 · Hasonlósággal képzett norma.** $\Phi(A)=TAT^{-1}$ lineáris és injektív, ezért $\|\Phi(A)\|$ teljesíti az első négy axiómát. Az ötödikhez
$$\Phi(AB)=(TAT^{-1})(TBT^{-1}),\qquad \|\Phi(AB)\|\le\|\Phi(A)\|\|\Phi(B)\|.$$
Ortogonalitásnál $T^{-1}=T^T$ és $\|Tx\|_2=\|x\|_2$. A bal becsléshez írd fel $A=T^{-1}(TAT^{-1})T$. A két irány a szubmultiplikativitással, $\|T\|_2=\|T^{-1}\|_2=1$ alapján adja $\|TAT^{-1}\|_2=\|A\|_2$.

**2025. május/1 · Két mátrixnorma összege.** Az első négy axiómát add össze. Az ötödikhez
$$
\|AB\|_c\le\|A\|_a\|B\|_a+\|A\|_b\|B\|_b
\le(\|A\|_a+\|A\|_b)(\|B\|_a+\|B\|_b).
$$
A vegyes tagok nemnegatívak. $\|I\|_c=\|I\|_a+\|I\|_b\ge2$, így az összegnormát semmilyen vektornorma nem indukálja.

**2025. december/1 · $\|A\|_T=\|T^{-1}\|\|TA\|$.** Az első négy axiómát $A\mapsto TA$ linearitása, invertálhatósága és a pozitív $s=\|T^{-1}\|$ szorzó adja. Az ötödikhez először használd azt, hogy
$$
\|A\|=\|T^{-1}(TA)\|\le s\|TA\|=\|A\|_T.
$$
Innen $\|AB\|_T=s\|(TA)B\|\le\|A\|_T\|B\|\le\|A\|_T\|B\|_T$. A felső becslés $\|A\|_T\le s\|T\|\|A\|=\operatorname{cond}(T)\|A\|$. A két ekvivalenciakonstans tehát $1$ és $\operatorname{cond}(T)$. Ha az eredeti norma illeszkedik, akkor $\|Ax\|_v\le\|A\|\|x\|_v\le\|A\|_T\|x\|_v$. Ha $\operatorname{cond}(T)=1$, a két norma minden mátrixra megegyezik. A 2024. decemberi feladatban a $T^{-1}$ a szorzaton belül van, ebben a feladatban $\|T^{-1}\|$ skalár.

*Alkalmazott források EA06, 16., 20–26., 33., 37–40. o. · EA07, 4–6. o. · GY7, 9–17. o. · PT 3.2.2.*

## 2. Kondíciószám, inverz, sajátérték

### 2.1 Képletek és számolási sorrend

Négyzetes, invertálható $A$-ra $\operatorname{cond}_v(A)=\|A\|_v\|A^{-1}\|_v$. Szinguláris $A$ esetén a képletben szereplő inverz nem létezik.

1. **1-es vagy $\infty$-es kondíciószámhoz** invertálj a $[A\mid I]\to[I\mid A^{-1}]$ Gauss-eliminációval. $2\times2$-ben $A^{-1}=\frac1{ad-bc}\begin{pmatrix}d&-b\\-c&a\end{pmatrix}$. Ha $A$ blokkokra esik, a blokkokat külön invertáld. A sor- és oszlopösszegben az elemek abszolút értékei szerepelnek. Ugyanazt a normát használd $A$-ra és $A^{-1}$-re.
2. **Általános 2-es normához** számold $A^TA$ sajátértékeit. $\operatorname{cond}_2(A)=\sqrt{\lambda_{\max}(A^TA)/\lambda_{\min}(A^TA)}$. Ezzel elég egy sajátérték-számítás.
3. **Szimmetrikus $A$-nál** közvetlenül $A$ sajátértékeivel dolgozz. $\operatorname{cond}_2(A)=\max_i|\lambda_i|/\min_i|\lambda_i|$. Ha minden $\lambda_i>0$, $A$ szimmetrikus pozitív definit (SPD), ezért $\operatorname{cond}_2(A)=M/m$, ahol $m=\min_i\lambda_i$, $M=\max_i\lambda_i$.
4. **Összehasonlításhoz** tetszőleges mátrixnormában $\operatorname{cond}(A)\ge \rho(A)\rho(A^{-1})=\max_i|\lambda_i|/\min_i|\lambda_i|$. Szimmetrikus $A$-nál a jobb oldal pontosan $\operatorname{cond}_2(A)$, így $\operatorname{cond}_2(A)\le\operatorname{cond}_\infty(A)$. Ha csak az egyenlőtlenséget kérik, elég ez a lánc.
5. **Érzékenységhez** a nagy kondíciószám azt jelzi, hogy lehet olyan kicsi relatív adatváltozás, amely erősen felnagyítódik a megoldásban. A jobb oldal perturbációjára $\delta_x\le\operatorname{cond}(A)\delta_b$.

**Gyors karakterisztikus polinom.** Végig ugyanazt a konvenciót használd, itt $\chi_C(\lambda)=\det(\lambda I-C)$. A gyökök ugyanazok, ha $\det(C-\lambda I)$-ből indulsz. Fejts ki a legtöbb nullát tartalmazó sor vagy oszlop szerint. Háromszögmátrixnál a főátló adja a sajátértékeket. Azonos átlóelemű, izolált blokk esetén előbb emeld ki a hozzá tartozó tényezőt. $3\times3$-ban $\sum_i\lambda_i=\operatorname{tr}C$ és $\prod_i\lambda_i=\det C$ gyors ellenőrzés. A két gyakori, $3\times3$-as alakhoz rögtön használható kifejtés.

$$
\begin{aligned}
C&=\begin{pmatrix}0&u&v\\w&0&0\\z&0&0\end{pmatrix}
&\Longrightarrow\quad \chi_C&=\lambda(\lambda^2-uw-vz),\\
C&=\begin{pmatrix}0&u&0\\v&0&w\\0&z&0\end{pmatrix}
&\Longrightarrow\quad \chi_C&=\lambda(\lambda^2-uv-wz).
\end{aligned}
$$

Például ha $uw+vz<0$, a két nemzérus gyök képzetes, mindkettő modulusa $\sqrt{|uw+vz|}$. Ha $a_{ii}$ azonos, trükk az $A=dI+E$ felírás, ekkor $\lambda_i(A)=d+\lambda_i(E)$.

*Források EA06, 26–38. o. · EA07, 4–11. o. · EA08, 37–38. o. · GY8, 2–5. o. · PT 2.2.2., 3.2.3.*

### 2.2 ZH-eredmények és számolási nyomok

| ZH-feladat | Ellenőrző adatok | Válasz |
|---|---|---|
| 2020/2 | $\chi_A=(\lambda-2)(\lambda^2-6)$, $\lVert A\rVert_\infty=4$, $\lVert A^{-1}\rVert_\infty=2/3$ | $\operatorname{cond}_2=\sqrt6/2$ és $\operatorname{cond}_\infty=8/3$. Az egyenlőtlenség az általános szimmetrikus becslésből is megvan. |
| 2021/2 | $\chi_A=(\lambda-1)(\lambda-3)(\lambda-8)$, $\lVert A\rVert_\infty=10$, $\lVert A^{-1}\rVert_\infty=29/24$ | $\operatorname{cond}_2=8\le\operatorname{cond}_\infty=145/12$. |
| 2024. május/1 | $\det A=x^2-y^2$, $A^{-1}=(x^2-y^2)^{-1}\begin{pmatrix}x&-y\\-y&x\end{pmatrix}$, $\lVert A\rVert_1=x+y$, $\lVert A^{-1}\rVert_1=1/(x-y)$ | $\operatorname{cond}_1=(x+y)/(x-y)$. Nagy, amikor $x-y$ kicsi $x+y$-hoz viszonyítva, vagyis $y/x$ közel van $1$-hez. |
| 2024. december/2 | Sajátértékek $-1,2,5$. A $2\times2$-es blokk inverze $\frac15\begin{pmatrix}-2&-3\\-3&-2\end{pmatrix}$, a maradék átlóelem $1/2$. | $\lVert A\rVert_1=5,\ \lVert A^{-1}\rVert_1=1$, így $\operatorname{cond}_1=5$. A legkisebb abszolút sajátérték $1$, így $\operatorname{cond}_2=5$. |
| 2025. május/2(a–b) | $\chi_A=(\lambda-2)((\lambda-2)^2-2)$, szimmetrikus, $m=2-\sqrt2>0$, $M=2+\sqrt2$ | $\operatorname{cond}_\infty=4\cdot2=8$, $\operatorname{cond}_2=3+2\sqrt2$. |
| 2025. december/2 | $\chi_A=(\lambda-2)((\lambda-6)(\lambda-2)-5)=(\lambda-2)(\lambda-1)(\lambda-7)$. Szimmetrikus, mindhárom gyök pozitív. | $\operatorname{cond}_\infty=9\cdot17/14=153/14$, $\operatorname{cond}_2=7$. |

A 2025. májusi és decemberi feladat inverzei ebben a sorrendben.
$$
\frac14\begin{pmatrix}3&-1&-2\\-1&3&2\\-2&2&4\end{pmatrix},
\qquad
\frac1{14}\begin{pmatrix}4&4&2\\4&11&2\\2&2&8\end{pmatrix}.
$$
Az inverzek maximális abszolút sorösszege rendre $8/4$ és $17/14$. E két érték és az $A$-beli $4$, illetve $9$ a kondíciószámhoz szükséges négy köztes adat.

## 3. Lineáris iteráció · közös képletek és pontosság

Legyen $x^{(k+1)}=Bx^{(k)}+c$ és $x^*=Bx^*+c$.

$$
\begin{aligned}
e^{(k)}&=x^{(k)}-x^*=B^k e^{(0)},\\
x^{(1)}-x^{(0)}&=(B-I)x^{(0)}+c.
\end{aligned}
$$

**Konvergencia minden kezdővektorból az egyértelmű fixponthoz** pontosan akkor áll fenn, ha $\rho(B)<1$. Elegendő egy alkalmas mátrixnormában $\|B\|<1$-et kimutatni. Ha $\|B\|_\infty\ge1$, próbáld az oszlopnormát vagy számold a spektrálsugarat. Egyetlen $\rho(B)\ge1$ eredményből már következik, hogy nincs minden kezdővektorra ilyen konvergencia.

**Banach-tétel, az opcionális beugróhoz is.** Legyen $\varphi:\mathbb R^n\to\mathbb R^n$ olyan leképezés, amelyre valamely vektornormában $\|\varphi(x)-\varphi(y)\|\le q\|x-y\|$ minden $x,y$-ra, ahol $0\le q<1$. Ekkor létezik egyetlen $x^*=\varphi(x^*)$, és $x^{(k+1)}=\varphi(x^{(k)})$ minden $x^{(0)}$-ból ehhez tart. Az affin esetben $\varphi(x)-\varphi(y)=B(x-y)$. A két a priori hibabecslés ugyanabban az illeszkedő vektornormában
$$
\|e^{(k)}\|\le q^k\|e^{(0)}\|,\qquad
\boxed{\|e^{(k)}\|\le\frac{q^k}{1-q}\|x^{(1)}-x^{(0)}\|}.
$$
A második a szokásos ZH-választás, mert a valódi $x^*$ értéke nélkül számolható.

**Lépésszám szigorú $\varepsilon$-hibára.** Legyen $d=\|x^{(1)}-x^{(0)}\|$ és $K=d/(1-q)$. Ha $0<q<1$, $d>0$ és $K\ge\varepsilon$, akkor
$$
Kq^k<\varepsilon\quad\Longleftrightarrow\quad
k>\frac{\log(K/\varepsilon)}{\log(1/q)}.
$$
A legkisebb, ezzel a korláttal garantált egész a jobb oldal egészrésze plusz $1$. Ha a kérés $\le\varepsilon$, akkor felfelé kerekíts. Ha $K<\varepsilon$, az a priori korlát már $k=0$-ra elég. Ha $d=0$, már a kezdőpont a fixpont. Ha $q=0$, egy lépés elég. Logaritmus nélkül is lehet egy magasabb egész $k$-t közvetlen behelyettesítéssel igazolni. Ha a feladat a képletet kéri, az egyenlőtlenség és a logaritmusos alak legyen leírva.

**Normaválasztás.** $\rho(B)<1$ megadja a konvergenciát. A konkrét hibabecsléshez válassz $q$-t úgy, hogy $\|B\|$ a megnevezett vektornormához illeszkedjen. Szimmetrikus $B$-nél $\rho(B)=\|B\|_2$. Nemszimmetrikus $B$-nél például $q=\|B\|_\infty<1$ a $\|\,\cdot\,\|_\infty$ hibához. Ha csak ilyen becslésed van, de 2-es hibát kérnek, használható $\|e\|_2\le\sqrt n\|e\|_\infty$. A két különböző módszer sebességéhez a spektrálsugarat használd. Egy konkrét kezdőhiba gyorsabban is csökkenhet, mint amit a leglassabb sajátirány alapján vársz.

*Források EA08, 9–18. o. · EA09, 20–22. o. · GY9, 3–5., 7–9. o. · GY10, 4–7. o. · PT 4.2.1–4.2.3.*

## 4. Jacobi, csillapított Jacobi és Gauss–Seidel

Itt $A=D+L+U$, ahol $D$ a főátló, $L$ a főátló **alatti** rész, $U$ a főátló **feletti** rész. A részmátrixokba $A$ elemei az eredeti előjelükkel kerülnek. Feltétel $a_{ii}\ne0$.

### 4.1 Jacobi

$$
B_J=-D^{-1}(L+U)=I-D^{-1}A,\quad c_J=D^{-1}b,\qquad
x_i^{(k+1)}=\frac{b_i-\sum_{j\ne i}a_{ij}x_j^{(k)}}{a_{ii}}.
$$

- A $B_J$ főátlója nulla. Az $i$-edik sor átlón kívüli elemei $-a_{ij}/a_{ii}$, a konstans $b_i/a_{ii}$. Az összes koordinátát a régi vektorból számold.
- Soronkénti szigorú diagonális dominanciához minden $i$-re $|a_{ii}|>\sum_{j\ne i}|a_{ij}|$ kell. Ekkor $q=\|B_J\|_\infty=\max_i\sum_{j\ne i}|a_{ij}/a_{ii}|<1$, így konvergens.
- Ha egy sorban egyenlőség van, térj át spektrálsugárra, másik normára vagy alkalmazható szerkezeti tételre. SPD **és** tridiagonális $A$ esetén a tanult tétel biztosítja a Jacobi-konvergenciát. A puszta SPD elegendő a Gauss–Seidel-hez, a Jacobihoz további igazolás kell.

### 4.2 Csillapított Jacobi

$$
B_{J(\omega)}=(1-\omega)I+\omega B_J,\quad
c_{J(\omega)}=\omega c_J,\quad
\mu_i(\omega)=1-\omega+\omega\lambda_i(B_J).
$$

A koordinátás alakban $x_i^{(k+1)}=(1-\omega)x_i^{(k)}+\omega x_{i,J}^{(k+1)}$, ahol a második tag a régi koordinátákból számolt Jacobi-lépést használja. Ha $J(1)$ konvergens, bármely $0<\omega<1$ biztosan jó, mert
$$
|\mu_i|\le(1-\omega)+\omega|\lambda_i(B_J)|<1.
$$
**Egy vagy két jó értékhez** írj $\omega=1/2$-et, illetve $\omega=1/4$-et is, és hivatkozz a fenti tételre. **Pontos tartományhoz** oldd meg egyenként a $|1-\omega+\omega\lambda_i|<1$ feltételeket, és vedd a metszetüket. $\omega=1$ a közönséges Jacobi. A gyorsasághoz a $\max_i|\mu_i(\omega)|$ minimumát keresd, ahogy a függelékben szerepel.

### 4.3 Gauss–Seidel

$$
B_S=-(D+L)^{-1}U,\qquad c_S=(D+L)^{-1}b,
$$
$$
x_i^{(k+1)}
=\frac{b_i-\sum_{j<i}a_{ij}x_j^{(k+1)}-\sum_{j>i}a_{ij}x_j^{(k)}}{a_{ii}},
\qquad i=1,\ldots,n.
$$

**Kézzel gyorsan.** Írd fel sorrendben az egyenleteket. Ha $x_i^{(k+1)}$-et számolod, a korábbi koordinátákból az új értékeket használd. $B_S,c_S$ meghatározásához az új koordinátákat helyettesítsd vissza szimbolikusan. Az így kapott régi $x_j^{(k)}$-k együtthatói adják $B_S$-t, az állandó tagok $c_S$-t. Egyenértékű eljárás a $(D+L)[B_S\mid c_S]=[-U\mid b]$ alsó háromszögű rendszer soronkénti megoldása. Az első oszlop $B_S$-ben zérus, mert $U$-ban is az.

**Konvergencia.** Soronként szigorúan diagonálisan domináns $A$ esetén $\|B_S\|_\infty\le\|B_J\|_\infty<1$. Ha $A$ SPD, az a Gauss–Seidelhez önmagában elég. Tridiagonális $A$-nál $\rho(B_S)=\rho(B_J)^2$, így a két módszer egyszerre konvergens vagy divergens a minden kezdővektorra vonatkozó tesztben. Ha $0<\rho(B_J)<1$, Seidel aszimptotikusan gyorsabb. A négyzetes kapcsolat a hibacsökkenési faktorokra vonatkozik. A $k$-hoz szükséges hibakorláthoz célszerű külön kiszámolni $\|B_S\|_\infty$-t.

*Források EA08, 23., 26–38. o. · EA09, 5–9., 20–22. o. · GY9, 6–13. o. · GY10, 2–8. o. · PT 4.2.2–4.2.4.*

## 5. Richardson-iteráció

$$
x^{(k+1)}=x^{(k)}+p(b-Ax^{(k)})=(I-pA)x^{(k)}+pb,\quad
B_R=I-pA,\quad c_R=pb.
$$

1. **Tételfeltételek.** Írd le, hogy $A=A^T$, majd a sajátértékek alapján, hogy $m=\min_i\lambda_i(A)>0$. A legnagyobb legyen $M=\max_i\lambda_i(A)$.
2. **Pontos tartomány SPD esetben.** $\lambda_i(B_R)=1-p\lambda_i(A)$, ezért $|1-p\lambda_i|<1\iff0<p<2/\lambda_i$. A metszet $\boxed{0<p<2/M}$. A határokon legalább egy modulus $1$.
3. **Optimális paraméter.** A két szélső sajátértékhez tartozó értéket egyenlítsd ki ellentétes előjellel. $1-pm=-(1-pM)$. Így
   $$p_0=\frac{2}{M+m},\qquad q_0=\rho(B_R(p_0))=\|B_R(p_0)\|_2=\frac{M-m}{M+m}.$$
   A normához az indok $B_R(p_0)$ szimmetriája. Ha $B_R(p_0)$-t is kérik, helyettesíts vissza $I-p_0A$-ba. Ha $M=m$, $q_0=0$ és egy lépés elég.
4. **Hibabecslés.** $q_0^k\|x^{(1)}-x^{(0)}\|_2/(1-q_0)$, ahol $x^{(1)}-x^{(0)}=p_0(b-Ax^{(0)})$. Zérus kezdővektornál $d=|p_0|\|b\|_2$.
5. **Ha a tanult SPD-tétel nem alkalmazható.** Az $|1-p\lambda_i(A)|<1$ feltételeket közvetlenül vizsgáld. Pozitív valós $\lambda$ pozitív $p$-t, negatív valós $\lambda$ negatív $p$-t követel. Ha mindkét előjel előfordul, a metszet üres. Ha $\lambda=0$ is van, a hozzá tartozó átmenet-sajátérték minden $p$-re $1$.

*Források EA09, 26–35. o. · GY11, 2–6. o. · PT 4.2.5.*

## 6. ZH-eredmények · lineáris iterációk

A vektorokat oszlopvektorként értelmezd. A $\rho$-értékek az adott átmenetmátrixhoz tartoznak. A lépésszámok a feltüntetett analitikus hibakorláttal garantált értékek.

### 2020/3–5

$$
B_J=\frac12\begin{pmatrix}0&-1&0\\1&0&1\\0&-1&0\end{pmatrix},
\quad c_J=(1/2,-2,1/2)^T,\qquad
B_S=\frac18\begin{pmatrix}0&-4&0\\0&-2&4\\0&1&-2\end{pmatrix},
\quad c_S=(1/2,-7/4,11/8)^T.
$$

- **3(a–c)** $\chi_{B_J}=\lambda(\lambda^2+1/2)$, így a gyökök $0,\pm i/\sqrt2$ és $\rho(B_J)=1/\sqrt2<1$. Két jó csillapítás $\omega=1/2$ és $1/4$. A teljes tartomány itt $0<\omega<4/3$, mert $(1-\omega)^2+\omega^2/2<1$ és $|1-\omega|<1$ egyaránt kell.
- **4(a–e)** A $B_S$-ből $\|B_S\|_\infty=3/4<1$. Az $(1,1,1)^T$ kezdésnél a koordináták rendre $x_1^{(1)}=(1-1)/2=0$, $x_2^{(1)}=(4-0-1)/(-2)=-3/2$, $x_3^{(1)}=(1+3/2)/2=5/4$. Így $d=5/2$, a hibakorlát $10(3/4)^k$, és $10^{-3}$-hoz $k>\log(10000)/\log(4/3)$, vagyis **33 lépés**.
- **5(a–b)** $\sigma(A)=\{2,\sqrt6,-\sqrt6\}$. $A$ szimmetrikus és indefinit. A $2$-höz tartozó teszt $p>0$-t, a $-\sqrt6$-hoz tartozó $p<0$-t követel. **Nincs megfelelő valós $p$.**

### 2021/3–5

$$
B_J=\begin{pmatrix}0&1/3&0\\1/6&0&-1/2\\0&-1&0\end{pmatrix},
\quad c_J=(-1,0,1)^T,\qquad
B_S=\begin{pmatrix}0&1/3&0\\0&1/18&-1/2\\0&-1/18&1/2\end{pmatrix},
\quad c_S=(-1,-1/6,7/6)^T.
$$

- **3(a–c)** $\chi_{B_J}=\lambda(\lambda^2-5/9)$, tehát $\rho(B_J)=\sqrt5/3<1$. A csillapításra jó $\omega=1/2$ a $0<\omega<1$ tétel alapján.
- **4(a–d)** $\|B_S\|_\infty=5/9<1$. Az $(1,1,1)^T$-ből sorban $x_1^{(1)}=(-3+1)/3=-2/3$, $x_2^{(1)}=(-2/3-3)/6=-11/18$, $x_3^{(1)}=(3-3(-11/18))/3=29/18$. Tridiagonális $A$ miatt $\rho(B_S)=\rho(B_J)^2=5/9<\sqrt5/3$, **Gauss–Seidel gyorsabb**.
- **5(a–d)** Az előző sajátérték-számításból $\sigma(A)=\{1,3,8\}$, $A$ SPD. $p\in(0,1/4)$, $p_0=2/9$, $q_0=7/9=\|B_R(p_0)\|_2$. $x^{(0)}=0$ esetén $d=(2/9)\sqrt{18}=2\sqrt2/3$ és $\|e^{(k)}\|_2\le3\sqrt2(7/9)^k$. $k>\log(3000\sqrt2)/\log(9/7)\approx33{,}24$, tehát **34 lépés**.

### 2024. május/2–3

A 2. feladatban
$$
B_J=\begin{pmatrix}0&0&-1/2\\1/2&0&1/2\\-1/3&0&0\end{pmatrix},
\quad c_J=(1/2,1,1)^T,\qquad
B_S=\begin{pmatrix}0&0&-1/2\\0&0&1/4\\0&0&1/6\end{pmatrix},
\quad c_S=(1/2,5/4,5/6)^T.
$$

- **2(a–c)** A $B_J$ második oszlopa nulla. Kifejtéssel $\chi_{B_J}=\lambda(\lambda^2-1/6)$, így $\rho(B_J)=1/\sqrt6$. Gauss–Seidelhez $\|B_S\|_\infty=1/2$. Az $x^{(0)}=0$ kezdés miatt $x^{(1)}=c_S$, $d=5/4$, így $\|e^{(k)}\|_\infty\le(5/2)2^{-k}$. $2^k>250$ teljesül **8 lépéstől**.
- **3(a–c)** A 3. feladatnak más az $A$-ja. $\chi_A=(\lambda-2)((\lambda-3)(\lambda-2)-2)=(\lambda-1)(\lambda-2)(\lambda-4)$, így a szimmetrikus $A$ pozitív definit. $0<p<1/2$, $p_0=2/5$, $q_0=3/5$, és
  $$B_R(p_0)=\frac15\begin{pmatrix}-1&-2&2\\-2&1&0\\2&0&1\end{pmatrix}.$$
  Mivel $b=(2,-1,2)^T$, $x^{(0)}=0$ és $\|b\|_2=3$, $d=6/5$. A korlát $3(3/5)^k<10^{-2}$-hez $k>\log(300)/\log(5/3)\approx11{,}17$, tehát **12 lépés**.

### 2024. december/3–5

$$
B_J=-\tfrac12\begin{pmatrix}0&1&0\\1&0&1\\0&1&0\end{pmatrix},
\quad c_J=(-4,0,0)^T,\qquad
B_S=\tfrac18\begin{pmatrix}0&-4&0\\0&2&-4\\0&-1&2\end{pmatrix},
\quad c_S=(-4,2,-1)^T.
$$

- **3** $\rho(B_J)=1/\sqrt2$ a $\lambda(\lambda^2-1/2)$ gyökei alapján. A sornorma itt $1$. A spektrálsugár igazolja a konvergenciát.
- **4(a–c)** $\|B_S\|_\infty=3/4$. Az $(1,2,3)^T$ kezdésnél $x_1^{(1)}=(-8-2)/2=-5$, $x_2^{(1)}=(5-3)/2=1$, $x_3^{(1)}=-1/2$. $d=6$, a hibakorlát $24(3/4)^k$. A kért képlet $k>\log(24000)/\log(4/3)\approx35{,}06$, vagyis **36 lépés** a szigorú $10^{-3}$ hibához.
- **5(a–c)** A Richardson alapjául szolgáló $A$ sajátértékei $2,2-\sqrt2,2+\sqrt2$, mind pozitívak. $0<p<2/(2+\sqrt2)$, $p_0=1/2$, $q_0=\|B_R(p_0)\|_2=1/\sqrt2$. Sőt $B_R(p_0)=B_J$ és $p_0b=c_J$, mert $D=2I$. Sebességsorrend $\rho(B_S)=1/2<\rho(B_J)=\rho(B_R(p_0))=1/\sqrt2$. **Seidel gyorsabb, Jacobi és optimális Richardson egyforma.**

### 2025. május/2(c–f)

$$
B_J=\tfrac12\begin{pmatrix}0&0&-1\\0&0&1\\-1&1&0\end{pmatrix},
\quad
B_S=\tfrac12\begin{pmatrix}0&0&-1\\0&0&1\\0&0&1\end{pmatrix},
\quad c_J=c_S=(0,0,1)^T.
$$

- **2(c)** $\chi_{B_J}=\lambda(\lambda^2-1/2)$, így $\rho=1/\sqrt2$. Az $(1,0,2)^T$ kezdésből $x_J^{(1)}=(-1,1,1-(1-0)/2)^T=(-1,1,1/2)^T$.
- **2(d)** $\|B_S\|_\infty=1/2$ vagy alkalmazható az SPD-tétel. Az első két új koordináta $-1,1$. Ezekkel $x_3^{(1)}=1-(-1-1)/2=2$, vagyis $x_S^{(1)}=(-1,1,2)^T$.
- **2(e–f)** $0<p<2/(2+\sqrt2)$, $p_0=1/2$, $q_0=1/\sqrt2$. $x^{(0)}=0$ kezdésnél $d=\|b/2\|_2=1$, $\|e^{(k)}\|_2\le (1/\sqrt2)^k/(1-1/\sqrt2)$. A logaritmusos küszöb $k>\log(1000/(1-1/\sqrt2))/\log\sqrt2\approx23{,}47$, így **24 lépés** a legkisebb egész, amelyet ez a korlát garantál. Számológép nélkül $1-1/\sqrt2>1/4$ alapján a $k=24$-hez tartozó hibakorlát $2^{-12}/(1-1/\sqrt2)<4/4096<10^{-3}$.

### 2025. december/3–5

$$
B_J=\begin{pmatrix}0&1/3&1/6\\1&0&0\\1/2&0&0\end{pmatrix},
\quad
B_S=\begin{pmatrix}0&1/3&1/6\\0&1/3&1/6\\0&1/6&1/12\end{pmatrix},
\quad c_J=c_S=(0,0,1)^T.
$$

- **3(a–b)** $\chi_{B_J}=\lambda(\lambda^2-5/12)$. $\rho(B_J)=\sqrt{5/12}<1$. Az $(-2,3,6)^T$ kezdésből az első koordináta $3/3+6/6=2$, a második $-2$, a harmadik $1+(-2)/2=0$, vagyis $x_J^{(1)}=(2,-2,0)^T$.
- **4(a–c)** Az első új koordináta $2$, így a második $2$, a harmadik $1+2/2=2$. $x_S^{(1)}=(2,2,2)^T$, $d_\infty=4$. $q=\|B_S\|_\infty=1/2$, ezért $\|e^{(k)}\|_\infty\le 8\cdot2^{-k}$. $2^k>8000$-hez **13 lépés** elég.
- **5(a–c)** $\sigma(A)=\{1,2,7\}$, $A$ SPD. $0<p<2/7$, $p_0=1/4$, $q_0=3/4$ a 2-es normában. A képlet $\|e^{(k)}\|_2\le4(3/4)^k\|x^{(1)}-x^{(0)}\|_2$. Ha a 4. feladat kezdővektorával helyettesítesz, $x^{(1)}-x^{(0)}=(6,-5/2,-3)^T$, így a korlát $2\sqrt{205}(3/4)^k$. $\rho(B_S)\le1/2<3/4=\rho(B_R(p_0))$, tehát **Seidel gyorsabb**. A pontos $\rho(B_S)=5/12$ is kiolvasható a rang-egy szerkezetből vagy a karakterisztikus polinomból.

## 7. Részleges LU-felbontás

### 7.1 Kézi recept

A cél $A=LU-Q$. Itt $L$ egységátlójú alsó háromszögmátrix, $U$ felső háromszögmátrix, $J$ az átlón kívüli tiltott pozíciók halmaza. A $J$-beli helyeken a megfelelő $L$- vagy $U$-elem zérus, $J$-n kívül $(LU)_{ij}=a_{ij}$.

1. Indíts $W=A$, $L=I$, $Q=0$ mátrixszal.
2. A $k$-adik lépés elején csak azokat az $(i,j)\in J$ helyeket kezeld, amelyekre $\min(i,j)=k$. Mentsd el **az aktuális** $w_{ij}$ ellentettjét $Q_{ij}$-be, majd írd $w_{ij}=0$-ra.
3. $i>k$ sorokra $l_{ik}=w_{ik}/w_{kk}$, majd $R_i\leftarrow R_i-l_{ik}R_k$ az aktuális blokkban. A számláló már a nullázás utáni érték. Az $L$-be a hányados kerül az eredeti előjelével.
4. Folytasd a következő jobb alsó blokkban. A végső felső háromszög a $U$. Ellenőrzés $Q=LU-A$ és $Q_{ij}=0$, ha $(i,j)\notin J$.

**Mire figyelj a papíron.** $J$-t oszd a $\min(i,j)=k$ csoportokba. A második és későbbi csoport eleme már módosulhatott az eliminációban. Egy korán kinullázott zérus hely visszatöltődhetne, ezért az előírt lépésben nullázz. A kézi algoritmus a sorcserétől mentes, nemzérus pivotokra vonatkozik. A létezésre és egyértelműségre tanult elégséges feltétel, hogy $A$ a soraira vagy oszlopaira nézve szigorúan diagonálisan domináns legyen.

*Források EA10, 5–11., 13–33. o. · GY12, 2., 4–5. o. · PT 2.2.6., 68–72. o.*

### 7.2 A három korábbi ZH ILU-felbontása

A táblázatban a kivett elemek **a munkamátrixból vett értékek**, $Q$-ba az ellentettjük kerül. A teljes megoldásban minden lépéshez írd mellé a hányadosokat és a megmaradt blokkot.

| Feladat | $k=1$-ben kivett | $k=2$-ben kivett | $k=3$-ban kivett | A pivotok sorrendje |
|---|---|---|---|---|
| 2020/6 | $w_{14}=3,\ w_{31}=-5$ | $w_{23}=3$ | $w_{34}=1$ | $2,1,3,-1$ |
| 2021/6 | $w_{13}=3,\ w_{31}=3$ | $w_{24}=-1$ | | $1,-1,-1,1$ |
| 2024. december/6 | $w_{14}=-2,\ w_{31}=-1$ | $w_{24}=4$ | | $2,2,1,2$ |

**2020/6**
$$
L=\begin{pmatrix}1&0&0&0\\-1&1&0&0\\0&1&1&0\\2&3&-2/3&1\end{pmatrix},
\quad U=\begin{pmatrix}2&-1&2&0\\0&1&0&1\\0&0&3&0\\0&0&0&-1\end{pmatrix},
\quad Q=\begin{pmatrix}0&0&0&-3\\0&0&-3&0\\5&0&0&-1\\0&0&0&0\end{pmatrix}.
$$
Az első elimináció utáni jobb alsó blokk $\begin{pmatrix}1&3&1\\1&3&2\\3&-2&2\end{pmatrix}$, a második utáni $\begin{pmatrix}3&1\\-2&-1\end{pmatrix}$.

**2021/6**
$$
L=\begin{pmatrix}1&0&0&0\\2&1&0&0\\0&-2&1&0\\1&-2&-1&1\end{pmatrix},
\quad U=\begin{pmatrix}1&1&0&2\\0&-1&-1&0\\0&0&-1&2\\0&0&0&1\end{pmatrix},
\quad Q=\begin{pmatrix}0&0&-3&0\\0&0&0&1\\-3&0&0&0\\0&0&0&0\end{pmatrix}.
$$
Az első elimináció utáni blokk $\begin{pmatrix}-1&-1&-1\\2&1&2\\2&3&-1\end{pmatrix}$, a második utáni $\begin{pmatrix}-1&2\\1&-1\end{pmatrix}$.

**2024. december/6**
$$
L=\begin{pmatrix}1&0&0&0\\-1&1&0&0\\0&2&1&0\\3&1&0&1\end{pmatrix},
\quad U=\begin{pmatrix}2&-5&1&0\\0&2&3&0\\0&0&1&4\\0&0&0&2\end{pmatrix},
\quad Q=\begin{pmatrix}0&0&0&2\\0&0&0&-4\\1&0&0&0\\0&0&0&0\end{pmatrix}.
$$
Az első elimináció utáni blokk $\begin{pmatrix}2&3&4\\4&7&4\\2&3&2\end{pmatrix}$, a második utáni $\begin{pmatrix}1&4\\0&2\end{pmatrix}$.

## 8. Nemlineáris egyenletek és Newton

### 8.1 Létezés, egyértelműség, konvergencia

**Nullhely.** Írd az egyenletet $f(x)=0$ alakba. Ha $f$ folytonos és $f(a)f(b)<0$, a Bolzano-tétel szerint van gyök $(a,b)$-ben. Ha $f'$ végig szigorúan pozitív vagy végig szigorúan negatív a belső pontokon, a szigorú monotonitás miatt a gyök egyértelmű. Ha valamely végponton $f=0$, azt kezeld külön.

**Fixpont-iteráció.** Írd az egyenletet ekvivalens $x=\varphi(x)$ alakba az adott intervallumon. Igazold a két feltételt külön.

1. $\varphi([a,b])\subseteq[a,b]$. Monoton $\varphi$ esetén elég a két végpont értékét kiszámolni. Máskor használj minimumot és maximumot vagy közvetlen becslést.
2. $\max_{x\in[a,b]}|\varphi'(x)|\le q<1$. A középértéktétel alapján ez kontrakciót ad. A maximumhoz használd az abszolút értéket, adott esetben a második deriváltat vagy egyszerű korlátot.

A Banach-tétel ezután megadja az egyértelmű fixpontot és a konvergenciát minden $x_0\in[a,b]$ esetén. Ha csak az első feltétel és folytonosság van meg, az intervallumos Brouwer-tétel a létezést adja. Az egyértelműséghez ilyenkor például $g(x)=x-\varphi(x)$ szigorú monotonitását igazold. Ha az eredeti intervallumon nem megy a kontrakciós teszt, keress kisebb invariáns intervallumot. Ha minden vizsgált kezdőpont képe beleesik, a további lépésekre már alkalmazható a tétel.

**Newton-képlet és a beugró levezetése.** Az $x_k$-beli érintő $y=f(x_k)+f'(x_k)(x-x_k)$. A következő közelítés az érintő zérushelye, ezért
$$
x_{k+1}=x_k-\frac{f(x_k)}{f'(x_k)}\qquad (f'(x_k)\ne0).
$$
A konkrét iterációhoz helyettesítsd be $f$-et és $f'$-t.

**Monoton Newton.** Pár sorban igazold, hogy $f\in C^2[a,b]$, létezik gyök, és $f'$-nek, valamint $f''$-nek állandó az előjele az alkalmazott intervallumon. Válassz egy konkrét $x_0$-t, amelyre $f(x_0)f''(x_0)>0$. Ha az alkalmas előjelű végponton $f''=0$, lépj beljebb, és válassz olyan végpontot egy szűkebb intervallumhoz, ahol a szorzat szigorúan pozitív és még teljesül az előjelváltás. Ezzel az iteráció monoton a gyökhöz tart.

*Források EA11, 5–6., 10., 14–22., 29–37. o. · EA12, 5–11. o. · GY13, 2–9. o. · PT 9.2.3–9.2.4.*

### 8.2 A két korábbi nemlineáris ZH-feladat

**2024. május/4(a–d)** · $f(x)=x^5-7x+3$, $x\in[0,1]$.

1. $f(0)=3$, $f(1)=-3$, és $f'(x)=5x^4-7\le-2<0$. A folytonos $f$-nek a Bolzano-tétel és a monotonitás miatt pontosan egy gyöke van.
2. $\varphi(x)=(x^5+3)/7$ növekvő, $\varphi([0,1])=[3/7,4/7]\subset[0,1]$, és $\max_{[0,1]}|\varphi'|=5/7<1$. Banach alapján minden $x_0\in[0,1]$-ből a fixponthoz tart, amely az átrendezés miatt $f$ gyöke.
3. Newton $x_{k+1}=x_k-(x_k^5-7x_k+3)/(5x_k^4-7)$.
4. $f''(x)=20x^3>0$ az $x>0$ pontokon. Használd például a $[1/4,1]$ intervallumot. $f(1/4)=1/1024+5/4>0$, $f(1)<0$, $f'<0$ és $f''>0$. $x_0=1/4$-nél $f(x_0)f''(x_0)>0$, így a Newton-sorozat monoton nő a gyökig.

**2025. május/3(a–c)** · $x=(3+\ln x)/2$, $x\in[1,2]$.

1. Legyen $f(x)=2x-3-\ln x$. $f(1)=-1$, $f(2)=1-\ln2>0$. A folytonos $f$ deriváltja $f'(x)=2-1/x\ge1>0$, tehát pontosan egy gyök van.
2. Newton $x_{k+1}=x_k-(2x_k-3-\ln x_k)/(2-1/x_k)$.
3. $f''(x)=1/x^2>0$ és $f'>0$ az egész intervallumon. $x_0=2$ esetén $f(2)f''(2)=(1-\ln2)/4>0$. A Newton-sorozat innen monoton csökken a gyökig. A létezést és egyértelműséget az eredeti $\varphi(x)=(3+\ln x)/2$ Banach-tesztjével is megkapod, mert $\varphi([1,2])=[3/2,(3+\ln2)/2]\subset[1,2]$ és $\max|\varphi'|=1/2$.

## 9. ProgHF2 · mind a nyolc megoldás

### HF1 · A külső szorzat 2-es normája

Ha $a=0$ vagy $b=0$, a két oldal nulla. Egyébként $C=ab^T$ és $Cx=a(b^Tx)$, ezért Cauchy–Schwarz szerint
$$
\|Cx\|_2=\|a\|_2|b^Tx|\le\|a\|_2\|b\|_2\|x\|_2.
$$
Az $x=b/\|b\|_2$ egységvektorral egyenlőség áll fenn. Az indukált norma definíciója így $\boxed{\|ab^T\|_2=\|a\|_2\|b\|_2}$. Másik út $C^TC=\|a\|_2^2bb^T$, amelynek a $b$-hez tartozó sajátértéke $\|a\|_2^2\|b\|_2^2$, a $b$-re merőleges irányokban a sajátérték $0$. Vedd a legnagyobb sajátérték gyökét.

*Források EA06, 7., 20., 24., 26. o. · EA07, 30–31. o.*

### HF2 · A külső szorzat 1-es és végtelen normája

Az $ij$-edik elem $a_i b_j$. Az oszlopösszeghez kiemelhető $|b_j|$, a sorösszeghez $|a_i|$:
$$
\begin{aligned}
\|ab^T\|_1&=\max_j\sum_i |a_i b_j|
=\max_j |b_j|\sum_i|a_i|=\|a\|_1\|b\|_\infty,\\
\|ab^T\|_\infty&=\max_i\sum_j |a_i b_j|
=\max_i |a_i|\sum_j|b_j|=\|a\|_\infty\|b\|_1.
\end{aligned}
$$

*Forrás EA06, 8., 26–28. o.*

### HF3 · $2\times2$-ben $\operatorname{cond}_1=\operatorname{cond}_\infty$

Az $A=\begin{pmatrix}a&b\\c&d\end{pmatrix}$ mátrixra és $\Delta=ad-bc\ne0$-ra
$$
\begin{aligned}
|\Delta|\|A^{-1}\|_1
&=\max\{|d|+|c|,\ |b|+|a|\}=\|A\|_\infty,\\
|\Delta|\|A^{-1}\|_\infty
&=\max\{|d|+|b|,\ |c|+|a|\}=\|A\|_1.
\end{aligned}
$$
Mindkét kondíciószám tehát ugyanaz, $\|A\|_1\|A\|_\infty/|\Delta|$. Az inverzes definíció feltétele $\Delta\ne0$.

*Források EA06, 26. o. · EA07, 4. o. · GY8, 2. o. · PT 3.2.3.*

### HF4 · Perturbációs lemma

A feladatban $q=\|A^{-1}\|\|B\|<1$ a feltétel. Írd $M=A^{-1}B$-t, ekkor $\rho(M)\le\|M\|\le q<1$. Így $-1$ nem sajátértéke $M$-nek, tehát $I+M$ invertálható. Ebből $A+B=A(I+M)$ invertálható. Jelöld $X=(A+B)^{-1}$-et. A következő közvetlen számítás tetszőleges mátrixnormában működik:
$$
\begin{aligned}
(A+B)X&=I\quad\Longrightarrow\quad X=A^{-1}-A^{-1}BX,\\
\|X\|&\le\|A^{-1}\|+q\|X\|,\\
\|X\|&\le\frac{\|A^{-1}\|}{1-\|A^{-1}\|\|B\|}.
\end{aligned}
$$
A nevező pozitív. Ugyanez a számítás $q=\|A^{-1}B\|$-vel is lefut, ha ez az érték kisebb $1$-nél.

*Források EA06, 16., 38. o. · EA07, 18–21. o.*

### HF5 · Paraméteres szimmetrikus tridiagonális mátrix

A főátló $2$, mindkét mellékátló $t$. Felírva
$$
B_J=-\tfrac t2\begin{pmatrix}0&1&0\\1&0&1\\0&1&0\end{pmatrix},\qquad
B_S=\begin{pmatrix}0&-t/2&0\\0&t^2/4&-t/2\\0&-t^3/8&t^2/4\end{pmatrix}.
$$
$\chi_{B_J}=\lambda(\lambda^2-t^2/2)$, tehát $\rho(B_J)=|t|/\sqrt2$. $\chi_{B_S}=\lambda^2(\lambda-t^2/2)$, tehát $\rho(B_S)=t^2/2$. Az utóbbi érték a tridiagonális $\rho(B_S)=\rho(B_J)^2$ tétellel is megkapható. **Mindkettő pontosan $-\sqrt2<t<\sqrt2$ esetén konvergens minden kezdővektorból.** A végpontokon $\rho=1$.

*Források EA08, 16–18., 26–30. o. · EA09, 5–9., 20. o. · GY9, 6–9. o. · GY10, 2–5. o.*

### HF6 · Eltérő Jacobi- és Seidel-paramétertartomány

A bemeneti $A=\begin{pmatrix}1&a&-a\\1&1&1\\a&a&1\end{pmatrix}$ főátlója $1$. A két átmenetmátrix és a konstansok
$$
B_J=\begin{pmatrix}0&-a&a\\-1&0&-1\\-a&-a&0\end{pmatrix},
\quad c_J=(1,2,3)^T,\qquad
B_S=\begin{pmatrix}0&-a&a\\0&a&-a-1\\0&0&a\end{pmatrix},
\quad c_S=(1,1,3-2a)^T.
$$

- **Jacobi.** $\chi_{B_J}=\lambda(\lambda^2+a^2-2a)$. A másik két sajátérték négyzete $2a-a^2$, így a modulusuk $\sqrt{|2a-a^2|}$, valós és képzetes esetben is. $\rho<1\iff |2a-a^2|<1\iff -1<1-(a-1)^2<1\iff0<(a-1)^2<2$. A pontos tartomány **$(1-\sqrt2,1)\cup(1,1+\sqrt2)$**. $a=1$-nél a sajátértékek között $\pm1$ van.
- **Gauss–Seidel.** A felső háromszögű $B_S$ főátlója $0,a,a$, ezért $\rho(B_S)=|a|$. A pontos tartomány **$(-1,1)$**.
- A $b$ mindkét esetben a konstansvektorra hat. A konvergencia tesztjét az átmenetmátrix adja.

*Források EA08, 16–18., 26–30. o. · EA09, 5–9. o. · GY9, 6–9. o. · GY10, 2–4. o.*

### HF7 · A végtelen gyökkifejezés és a rend

Legyen $x_0=0$ és $x_{k+1}=\varphi(x_k)=\sqrt{2+x_k}$. Az $x_k$ ezzel a $k$ gyökjelig terjedő véges kifejezés. $\varphi([0,2])=[\sqrt2,2]\subset[0,2]$, és
$$
0<\varphi'(x)=\frac{1}{2\sqrt{2+x}}\le\frac{1}{2\sqrt2}<1.
$$
Banach alapján létezik a határérték, és $x^*=\sqrt{2+x^*}$. Négyzetre emelve $(x^*-2)(x^*+1)=0$, a nemnegatív megoldás $x^*=2$. A konvergencia **elsőrendű**, mert $\varphi'(2)=1/4>0$. Közvetlenül ugyanez következik $x_k<2$ mellett a racionalizálásból:
$$
\frac{|x_{k+1}-2|}{|x_k-2|}=\frac1{\sqrt{2+x_k}+2}\longrightarrow\frac14.
$$

*Források EA11, 14–19., 29–37. o. · GY13, 5. o. · PT 9.2.3.*

### HF8 · $x_{k+1}=\sqrt{\cos x_k}$

A zárt $[0,1]$ intervallum jó választás. $\varphi([0,1])=[\sqrt{\cos1},1]\subset[0,1]$. Radiánban $1<\pi/3$, így $\cos1>1/2$. Az intervallumon ezért
$$
|\varphi'(x)|=\frac{|\sin x|}{2\sqrt{\cos x}}
\le\frac1{2\sqrt{\cos1}}<\frac1{\sqrt2}<1 .
$$
Banach alapján minden $x_0\in[0,1]$ esetén konvergens. A fixpont az $[0,1]$-beli egyetlen $x^2=\cos x$ megoldás, $x^*\approx0{,}824132$. **Bővebb kezdőtartomány** például $[-\pi/2,\pi/2]$. Sőt minden olyan valós $x_0$ jó, amelyre $\cos x_0\ge0$, mert ekkor már $x_1\in[0,1]$. Ez az összes $[-\pi/2+2\pi j,\pi/2+2\pi j]$ intervallum uniója ($j\in\mathbb Z$).

*Források EA11, 14–19., 25–27. o. · GY13, 4–6. o. A koszinuszos fixpontpélda módszerét a gyökös függvényre alkalmazva.*

## Függelék · az előadáson vagy gyakorlaton szereplő további képletek

Az itt szereplő összefüggések a mellékelt ZH-feladatok megoldásához közvetlenül nem szükségesek, de ugyanazon témakörökből használhatók. Néhány továbbvezeti a ProgHF2-ben is alkalmazott módszereket.

### A. Normák, sajátértékbecslés, érzékenység

**Vektornormák.** Az általános $p$-norma $\|x\|_p=(\sum_i|x_i|^p)^{1/p}$, $1\le p<\infty$. Ha $p_1\le p_2$, $\|x\|_{p_1}\ge\|x\|_{p_2}$ és $\lim_{p\to\infty}\|x\|_p=\|x\|_\infty$. Átváltási korlátok
$$
\|x\|_\infty\le\|x\|_1\le n\|x\|_\infty,\qquad
\|x\|_\infty\le\|x\|_2\le\sqrt n\|x\|_\infty,\qquad
\|x\|_2\le\|x\|_1\le\sqrt n\|x\|_2.
$$
Ellenpélda $0<p<1$-hez $\|(1,1)\|_p=2^{1/p}>2=\|(1,0)\|_p+\|(0,1)\|_p$. Véges dimenzióban a normák ekvivalensek. A konvergenciát bármelyik normában igazolhatod, a kért konkrét hibakorlátot a megadott normára kell átszámítani.

**Frobenius és elemenkénti maximum.**
$$
\|A\|_F^2=\operatorname{tr}(A^TA)=\sum_i\lambda_i(A^TA),\qquad
\|A\|_2\le\|A\|_F\le\sqrt n\,\|A\|_2.
$$
Mivel $\|Ax\|_2\le\|A\|_F\|x\|_2$, iterációnál $\|B\|_F<1$ is ad 2-es vektornormájú hibabecslést. $\|I\|_F=\sqrt n$, ezért $n>1$-nél a Frobenius-norma nem indukált. Ortogonális $Q$ esetén $\|QA\|_F=\|AQ\|_F=\|A\|_F$. A gyakorlat másik példája $\|A\|_m=n\max_{i,j}|a_{ij}|$. A szubmultiplikativitáshoz $|(AB)_{ij}|\le n\max|a_{ij}|\max|b_{ij}|$. A 2-es vektornormához $\|A\|_2\le\|A\|_F\le\|A\|_m$ biztosít illeszkedést. A skálázatlan, elemenkénti maximum $n>1$ esetén elbukik a szubmultiplikativitásnál, például a csupa egyes mátrix négyzetének elemei $n$-ek.

**Gersgorin és tridiagonális determináns a példatárból.** A sajátértékek az $|z-a_{ii}|\le R_i$ körlapok uniójában vannak, $R_i=\sum_{j\ne i}|a_{ij}|$. Szimmetrikus $A$ esetén a megfelelő valós intervallumok $[a_{ii}-R_i,a_{ii}+R_i]$. Ha a bal végpontok mind pozitívak, $A$ pozitív definit. Ha csak $M\le C$ ismert SPD mátrixra, $0<p<2/C$ biztos konvergenciát ad. Pontos $p$-tartományhoz a tényleges $M$ kell. Tridiagonális esetben $d_i$ az átló, $\ell_i,u_i$ az $i,i+1$ indexpár alatti és feletti elem. A vezető blokkok $\det(\lambda I-A_i)$ determinánsa
$$
h_0=1,\quad h_1=\lambda-d_1,\qquad h_i=(\lambda-d_i)h_{i-1}-\ell_{i-1}u_{i-1}h_{i-2}.
$$

**Karakterisztikus polinom nyomokból.** A példatár Fagyejev-féle módszerével $\chi_A(\lambda)=\lambda^n+p_1\lambda^{n-1}+\cdots+p_n$. Legyen $p_0=1$, $S_j=\operatorname{tr}(A^j)$. Sorban $p_j=-(S_j+p_1S_{j-1}+\cdots+p_{j-1}S_1)/j$. Háromdimenziós mátrixra elég $p_1=-\operatorname{tr}A$, $p_2=((\operatorname{tr}A)^2-\operatorname{tr}(A^2))/2$ és $p_3=-\det A$.

**Kondíciószám felbontásnál.** $\operatorname{cond}(\alpha A)=\operatorname{cond}(A)$, ha $\alpha\ne0$. Ortogonális $Q$ és invertálható $R$ esetén $\operatorname{cond}_2(QR)=\operatorname{cond}_2(R)$ és $\operatorname{cond}_2(Q)=1$. Invertálható $A$-ra $\operatorname{cond}_2(A^TA)=\operatorname{cond}_2(A)^2$. Cholesky-felbontásnál $A=LL^T$ és $\operatorname{cond}_2(A)=\operatorname{cond}_2(L)^2$. Az utóbbi két képlet útja $\|A^TA\|_2=\|A\|_2^2$ és az inverzre vett megfelelő azonosság. Közönséges LU-nál az $L$ és az $U$ külön-külön lehet rosszul kondicionált jól kondicionált $A$ mellett is.

*Források EA06, 5–17., 25–40. o. · EA07, 5–6., 24–25. o. · GY7, 6–17. o. · GY8, 5–8. o. · PT 3.2.1–3.2.3., 5.2.1., 5.2.3. 179–182. o.*

### B. A lineáris egyenletrendszer perturbációja és reziduuma

Legyen $A$ invertálható, $b\ne0$, $Ax=b$. Jelölje $\delta_A=\|\Delta A\|/\|A\|$, $\delta_b=\|\Delta b\|/\|b\|$ és $\delta_x=\|\Delta x\|/\|x\|$. Használj indukált mátrixnormát és a hozzá tartozó vektornormát.

| Mi változik? | Használható képlet |
|---|---|
| Csak a jobb oldal | $\delta_b/\operatorname{cond}(A)\le\delta_x\le\operatorname{cond}(A)\delta_b$ |
| Csak a mátrix | $\delta_x\le\operatorname{cond}(A)\delta_A/(1-\operatorname{cond}(A)\delta_A)$ |
| A mátrix és a jobb oldal is | $\delta_x\le\operatorname{cond}(A)(\delta_A+\delta_b)/(1-\operatorname{cond}(A)\delta_A)$ |

A két mátrixperturbációs sor feltétele $\operatorname{cond}(A)\delta_A<1$. Az egyenletrendszerek kivonásából
$$
(A+\Delta A)\Delta x=\Delta b-\Delta A\,x.
$$
Ha $\|M\|<1$, az $I+M$ invertálható és indukált normában $\|(I+M)^{-1}\|\le(1-\|M\|)^{-1}$. A levezetés $(I+M)^{-1}=I-M(I+M)^{-1}$ és $\|I\|=1$.

Közelítő $\tilde x$-re $r=b-A\tilde x$. $x-\tilde x=A^{-1}r$, így $\|x-\tilde x\|\le\|A^{-1}\|\|r\|$. $\tilde x\ne0$ esetén $\eta=\|r\|/(\|A\|\|\tilde x\|)$ a relatív maradék. Ha $(A+\Delta A)\tilde x=b$, akkor $r=\Delta A\tilde x$ és $\eta\le\|\Delta A\|/\|A\|$. A 2-es normában az alsó korlátot elérő perturbáció $\Delta A=r\tilde x^T/(\tilde x^T\tilde x)$, a HF1 alapján $\|\Delta A\|_2=\|r\|_2/\|\tilde x\|_2$.

*Forrás EA07, 8–23., 27–31. o.*

### C. További hibabecslések és reziduumos alak

**A posteriori hibabecslés.** Ismert, igazolt $q<1$ mellett a következő korlátok használhatók a friss eltérésből:
$$
\|x^{(k)}-x^*\|\le\frac{\|x^{(k+1)}-x^{(k)}\|}{1-q}
\le\frac q{1-q}\|x^{(k)}-x^{(k-1)}\|\quad(k\ge1).
$$
A tapasztalati $q^{(k)}\approx\|x^{(k+1)}-x^{(k)}\|/\|x^{(k)}-x^{(k-1)}\|$ a futás közbeni becsléshez használható, ha a nevező nem nulla. Ingadozásnál az előadásban szerepel $\sqrt{q^{(k)}q^{(k-1)}}$ simításként. Igazolt leállási garanciát a bizonyított $q$ értékével adj.

**Első lépés és maradék az általános kétrétegű alakban.** Minden alábbi esetben $P$ invertálható. Számold $r^{(k)}=b-Ax^{(k)}$, oldd meg $P s^{(k)}=r^{(k)}$, majd
$$
x^{(k+1)}=x^{(k)}+s^{(k)},\quad r^{(k+1)}=r^{(k)}-As^{(k)},\quad
B=I-P^{-1}A,\quad c=P^{-1}b.
$$

| Módszer | $P$ | A $P s=r$ lépés |
|---|---|---|
| Jacobi | $D$ | Átlóelemenként osztás. |
| Csillapított Jacobi | $D/\omega$ | $s=\omega D^{-1}r$. |
| Gauss–Seidel | $D+L$ | Előrehelyettesítés. |
| Relaxált Gauss–Seidel | $(D+\omega L)/\omega$ | $(D+\omega L)s=\omega r$, előrehelyettesítés. |
| Richardson | $I/p$ | $s=pr$. |
| ILU-iteráció | $LU$ az ILU-felbontásból | $Ly=r$ előre, majd $Us=y$ visszafelé. |

Az ILU-**iterációhoz** $A=P-Q$ alapján $B_{\mathrm{ILU}}=P^{-1}Q$, $c_{\mathrm{ILU}}=P^{-1}b$. Ha már ismered $P=LU$-t, a reziduumos lépéshez elég $A,L,U$ és $b$. Konvergenciájához a szokásos $B$-norma vagy spektrálsugár kell. Ha $x^{(0)}=0$, $x^{(1)}=P^{-1}b$, majd $x^{(2)}=P^{-1}(Qx^{(1)}+b)$.

**Kerekítési hiba felhalmozódása.** Ha $\|B\|\le q<1$ és $y^{(k+1)}=By^{(k)}+c+\epsilon^{(k)}$, $\|\epsilon^{(k)}\|\le\varepsilon$, akkor $z^{(k)}=x^{(k)}-y^{(k)}$ mellett
$$
z^{(k+1)}=Bz^{(k)}-\epsilon^{(k)},\qquad
\|z^{(k)}\|\le q^k\|z^{(0)}\|+
\frac{1-q^k}{1-q}\varepsilon,\qquad
\limsup_k\|z^{(k)}\|\le\frac{\varepsilon}{1-q}.
$$

*Források EA08, 12–20., 28–29., 35–36. o. · EA09, 7–8., 14–15., 26–28. o. · EA10, 35–47. o. · GY12, 2–8. o. A relaxált Seidel $P$-képlete a 9. előadás reziduumos alakjából következik.*

### D. Paraméterválasztások a gyakorlatból

**Csillapított Jacobi pontos és optimális paramétere valós spektrumnál.** Ha $B_J$ sajátértékei valósak és $\lambda_{\min}\le\lambda_{\max}<1$, akkor pozitív $\omega$-ra
$$
0<\omega<\frac{2}{1-\lambda_{\min}},\qquad
\omega_0=\frac{2}{2-\lambda_{\min}-\lambda_{\max}},\qquad
\rho(B_{J(\omega_0)})=\frac{\lambda_{\max}-\lambda_{\min}}{2-\lambda_{\min}-\lambda_{\max}}.
$$
A két szélső $1-\omega(1-\lambda_i)$ értéket egyenlítsd ki ellentétes előjellel. Ha a két szélső sajátérték ellentett, $\omega_0=1$. Képzetes vagy komplex $\lambda$ esetén magát a modulusfeltételt oldd meg, négyzetre emelve, a 2020-as példához hasonlóan.

**Relaxált Gauss–Seidel, $S(\omega)$.**
$$
\begin{aligned}
B_{S(\omega)}&=(D+\omega L)^{-1}((1-\omega)D-\omega U),\\
c_{S(\omega)}&=(D+\omega L)^{-1}\omega b,\\
x_i^{(k+1)}&=(1-\omega)x_i^{(k)}
+\frac{\omega}{a_{ii}}\left(b_i-\sum_{j<i}a_{ij}x_j^{(k+1)}
-\sum_{j>i}a_{ij}x_j^{(k)}\right).
\end{aligned}
$$
$\det B_{S(\omega)}=(1-\omega)^n$, mert a két tényező háromszögmátrix. Ha minden sajátérték modulusa $1$ alatti, $|1-\omega|^n<1$, azaz szükséges $0<\omega<2$. SPD $A$-nál ez egyben elegendő. SPD tridiagonális $A$ esetén
$$
\omega_0=\frac{2}{1+\sqrt{1-\rho(B_J)^2}},\qquad
\rho(B_{S(\omega_0)})=\omega_0-1.
$$
Ha $\rho(B_J)>0$, ez kisebb $\rho(B_S)=\rho(B_J)^2$-nél. Ha $\rho(B_J)=0$, akkor $\omega_0=1$. A 10. gyakorlat 4. feladatában az $A=\begin{pmatrix}1&-1\\1&1\end{pmatrix}$ esetén közönséges Seidellel $\rho=1$. $\omega=1/2$-vel viszont $\|B_{S(1/2)}\|_1=3/4$, így a relaxált változat konvergens.

**Richardson, lépésenként minimális reziduum.** $r=r^{(k)}$, és $r^{(k+1)}=r-pAr$. A $\|r-pAr\|_2^2=\|r\|_2^2-2p\,r^TAr+p^2\|Ar\|_2^2$ másodfokú függvény minimumhelye
$$
p_k=\frac{r^TAr}{\|Ar\|_2^2}\quad(Ar\ne0).
$$
Ha $Ar=0$, a reziduum ebben a lépésben $p$-től független. Ez a lépésenkénti optimum a reziduum 2-es normájára. A főrészben szereplő $p_0$ az állandó paraméterrel vett spektrálsugarat minimalizálja. Másik gyakorlati választás SPD-nél $p=2/c$, ha $c>\rho(A)$, mert ekkor $p<2/M$.

*Források EA08, 32–38. o. · EA09, 11–22., 29–33. o. · GY9, 10–13. o. · GY10, 7–8. o. · GY11, 6–7. o. · PT 4.2.4–4.2.5.*

### E. Felezés, lokális fixpont, konvergenciarend

**Intervallumfelezés.** $[a_0,b_0]=[a,b]$ és $f(a)f(b)<0$. $s_k=(a_k+b_k)/2$. Ha $f(s_k)=0$, megvan a gyök. Ha $f(a_k)f(s_k)<0$, a bal, ha $>0$, a jobb felet tartsd meg. $k$ felezés után $b_k-a_k=(b-a)/2^k$, a középpont hibája $|s_k-x^*|\le(b-a)/2^{k+1}$. Ha a gyök belső pont, a középponti egyenlőtlenség szigorú. Az alsó és felső végpont hibája legfeljebb $(b-a)/2^k$.

**Lokális fixponttétel.** Ha a $\xi$ körüli $[\xi-\delta,\xi+\delta]$ intervallumon $|\varphi'|\le q<1$, és valamely $0<r\le\delta$ mellett $|\varphi(\xi)-\xi|\le(1-q)r$, akkor $|\varphi(x)-\xi|\le q|x-\xi|+(1-q)r\le r$ az $[\xi-r,\xi+r]$ intervallumon. Alkalmazható a Banach-tétel. Zárt intervallumon a belőle kapott hibabecslések
$$
|x_k-x^*|\le q^k|x_0-x^*|\le q^k(b-a),\qquad
|x_k-x^*|\le\frac{q^k}{1-q}|x_1-x_0|.
$$
Ha egy ismert fixpont körül $|\varphi'(x^*)|<1$ és a derivált folytonos, válassz kellően kis intervallumot $\xi=x^*$ középponttal.

**Konvergencia pontos rendje.** $e_k=x_k-x^*$. A rend $p$, ha $\lim_{k\to\infty}|e_{k+1}|/|e_k|^p=c$, ahol $0<c<\infty$. A $p=1$ lineáris, $p=2$ kvadratikus. Sima $\varphi$ esetén, ha az első $p-1$ derivált zérus $x^*$-ban, a $p$-edik nem, és az iteráció konvergens, akkor $c=|\varphi^{(p)}(x^*)|/p!$. A Taylor-korlát $|e_{k+1}|\le M_p|e_k|^p/p!$, ahol $M_p=\max|\varphi^{(p)}|$ a közös intervallumon. $p=1$ esetén $c=|\varphi'(x^*)|$. Ha a vizsgált hányados határértéke nulla, a becslés legalább a vizsgált rendet támasztja alá. Külön vizsgáld, hogy egy lépésben elérted-e már a gyököt, mert onnantól a hányadosban a nevező is nulla.

**Logisztikus példa.** $N_{n+1}=rN_n-bN_n^2$. Ha $r>0$, az $x_n=bN_n/r$ helyettesítéssel $x_{n+1}=\varphi(x_n)=rx_n(1-x_n)$. A fixpontok $0$ és $1-1/r$, a derivált $\varphi'(x)=r(1-2x)$. A nemzérus fixpontnál $|\varphi'|=|2-r|<1$ pontosan $1<r<3$ esetén, tehát ekkor vonzó a közelében. Ez egy példa a lokális fixponttesztre.

*Források EA11, 5–7., 18–22., 29–37., 44–46. o. · GY13, 1–8. o. · PT 9.2.2–9.2.3.*

### F. Newton-változatok, húr és szelő

**Lokális Newton-korlát.** $f\in C^2[a,b]$, $f(x^*)=0$, a gyök belső pont. $m_1=\min|f'|>0$, $M_2=\max|f''|$, $K=M_2/(2m_1)$. Ha $K>0$ és
$$
|x_0-x^*|<\min\{1/K,x^*-a,b-x^*\},
$$
akkor $|e_{k+1}|\le K|e_k|^2$ és $|e_k|\le K^{-1}(K|e_0|)^{2^k}$. Ha $f''(x^*)\ne0$, a rend pontosan $2$, a határhányados $|f''(x^*)|/(2|f'(x^*)|)$. Ha $K=0$, $f$ lineáris ezen az intervallumon, és Newton egy lépésből megtalálja a gyököt.

**Többszörös gyök.** Ha $x^*$ ismerten $s$-szeres gyök, használható $x_{k+1}=x_k-s f(x_k)/f'(x_k)$. A másik előadásbeli változat a Newton-módszert $g=f/f'$-re alkalmazza, amiből
$$
x_{k+1}=x_k-\frac{f(x_k)f'(x_k)}{(f'(x_k))^2-f(x_k)f''(x_k)}
$$
adódik ott, ahol a műveletek értelmezhetők.

**Húrmódszer.** Kezdés $x_0=a,\ x_1=b$ ellentétes előjelekkel. $s$ a legutóbbi olyan index, amelyre $f(x_s)f(x_k)<0$, és
$$
x_{k+1}=x_k-\frac{f(x_k)(x_k-x_s)}{f(x_k)-f(x_s)}.
$$
A húrlépés hibájára $|e_{k+1}|\le K|x_s-x^*|\,|e_k|$. Ennek alapja az interpolációs maradéktag és az érintett szelő meredekségének $m_1$ alsó korlátja. Ha $K(b-a)<1$, az egymást követő új közelítésekre használható $q=K(b-a)$ geometriai korlát. Ha a két végpont $x_0=a,\ x_1=b$, az első ténylegesen számolt lépés $x_2$, így $|e_k|\le q^{k-1}|e_1|$ ($k\ge1$).

**Szelőmódszer.** Itt $s=k-1$ a fenti képletben. Két kezdőpont kell. Egyszerű gyökhöz elég közeli, különböző kezdőértékekkel és $f''(x^*)\ne0$ esetén a tanult rend $(1+\sqrt5)/2$. A nevezőben álló függvényérték-különbséget ellenőrizd.

**Többváltozós Newton.** $F(x)=0$, $J_F(x)=(\partial f_i/\partial x_j)_{i,j}$. Az iteráció egy lépésében oldd meg $J_F(x^{(k)})s^{(k)}=-F(x^{(k)})$, majd $x^{(k+1)}=x^{(k)}+s^{(k)}$. Ez az $x^{(k)}-J_F(x^{(k)})^{-1}F(x^{(k)})$ alak háromszögeléses vagy más LER-megoldással kivitelezve.

*Források EA12, 11–17., 19–27. o. · GY13, 9. o. · PT 9.2.4.*

### G. Polinomgyökök és Horner-algoritmus

**Gyökök abszolút értéke.** Ha $P(x)=\sum_{j=0}^n a_jx^j$, $a_0a_n\ne0$, minden komplex gyökre $r<|x^*|<R$ a tanult becsléssel:
$$
R=1+\frac{\max_{0\le j<n}|a_j|}{|a_n|},\qquad
r=\frac1{1+\max_{1\le j\le n}|a_j|/|a_0|}.
$$
Ha minden alsóbb együttható nulla, $P(x)=a_nx^n$ és a gyök $0$. Ha $a_0=0$, emeld ki az $x$ megfelelő hatványát és a megmaradt polinomra használd a képletet. Az alsó korlát az $x^nP(1/x)$ reciprok polinom felső korlátjából jön.

**Horner.** Hiányzó fokhoz írj $0$ együtthatót. Kezdj $h_n=a_n$-nel, majd $j=n-1,\dots,0$ sorrendben számold $h_j=a_j+\xi h_{j+1}$. $P(\xi)=h_0$. Egy sor $n$ szorzásból és $n$ összeadásból áll. A $P(x)-P(\xi)$ osztási hányadosa $(x-\xi)$-vel a $\sum_{j=1}^n h_jx^{j-1}$. Ebben ismételd meg a Horner-lépést ugyanott, ekkor a következő sor utolsó eleme $P'(\xi)$. Az $m$-edik ilyen szint maradéka $P^{(m)}(\xi)/m!$, így az utolsó elemek a $\xi$ körüli Taylor-együtthatók.

Példa az előadásból $P(x)=x^4-2x^3+3x^2-x+1$, $\xi=1$. Az első sor eredménye $1,-1,2,1,2$, ezért $P(1)=2$. A további maradékok $3,3,2,1$. Tehát $P'(1)=3$, $P''(1)=2!\cdot3=6$, $P'''(1)=3!\cdot2=12$.

*Források EA13, 4–10., 12–21. o. · GY13, 10–12. o. · PT 9.1.1., 9.2.1.*

## Feladatlefedés

| Feladatlap | A jegyzetben |
|---|---|
| 2020. december 1. · 1–6. feladat | 1.2 · 2.2 · 4 és 6 · 4 és 6 · 5 és 6 · 7 |
| 2021. december 3. · 1–6. feladat | 1.2 · 2.2 · 4 és 6 · 4 és 6 · 5 és 6 · 7 |
| 2024. május 15. · 1–4. feladat | 2.2 · 3–4 és 6 · 5–6 · 8 |
| 2024. december 12. · 1–6. feladat | 1.2 · 2.2 · 4 és 6 · 4 és 6 · 5 és 6 · 7 |
| 2025. május 14. · 1–3. feladat | 1.2 · 2–6 · 8 |
| 2025. május 14. · opcionális 1–5. beugró | 2.1 kondíciószám · 3 Banach · 5 Richardson · 7.1 ILU létezése · 8.1 Newton levezetése |
| 2025. december 1. · 1–5. feladat | 1.2 · 2.2 · 4 és 6 · 4 és 6 · 5 és 6 |
| ProgHF2 · HF1–HF8 | 9. fejezet, egyenként számozva |

**Forráskulcs.** EA06–EA13 a csomag `NM1_ea06.pdf`–`NM1_ea13.pdf` fájljai. GY7–GY13 a `gyakorlat_7.pdf`–`gyakorlat_13.pdf` fájlok. PT a `Numerikus_modszerek_peldatar.pdf`. A ZH és a `proghf2.pdf` dátumai és sorszámai a feladatokat azonosítják. A függelék a mellékelt előadások és gyakorlatok második ZH-hoz kapcsolódó anyagát követi.
