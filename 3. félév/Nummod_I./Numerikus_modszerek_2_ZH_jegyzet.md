# Numerikus módszerek I. – Felkészülés a 2. ZH-ra

**Lépésről lépésre követhető megoldási algoritmusok, kidolgozott mintaZH és gyakorlófeladatok**

A jegyzet az első ZH anyagának (mátrixműveletek, Gauss-elimináció, inverz) ismeretére épít. A képletek LaTeX-formátumban szerepelnek; matematikai Markdown-megjelenítőben (pl. Obsidian vagy VS Code matematikai előnézetében) olvashatók a legjobban.

## Tartalom

1. Mátrixnorma bizonyítása, ekvivalencia, illeszkedés
2. Kondíciószám, sajátérték, pozitív definitség
3. Jacobi-iteráció
4. Gauss–Seidel-iteráció, hibabecslés és lépésszám
5. Richardson-iteráció, optimális paraméter, sebesség
6. Függelék: a gyakorlófeladatok további bizonyításai és konkrét megoldásai
7. ZH előtti ellenőrzőlista

**Forrásjelölés:** M = `meo_zh2_20251201.pdf` (megoldókulcs); G7–G11 = `gyakorlat_7.pdf`–`gyakorlat_11.pdf`; P = `Numerikus_modszerek_peldatar.pdf` (nyomtatott oldalszámok); Gy = `num_mod_zh_gyakorlo (1).pdf`. A fő rész sorrendje a `zh2_20251201.pdf` feladatait követi. A függelék a Gy második ZH-hoz tartozó 3–4. oldalát dolgozza fel; az első két oldal az első ZH anyaga, ezért nem ismételjük meg. A levezetések a források módszereinek részletezései, nem új megoldási eljárások.

## 0. Alapjelölések és képletek

- $A=(a_{ij})$: az $i$-edik sor $j$-edik eleme $a_{ij}$.
- $I$: egységmátrix, $A^T$: transzponált, $A^{-1}$: inverz.
- $Ax=b$: lineáris egyenletrendszer (LER); $x^*$ a pontos megoldás, $x^{(k)}$ a $k$-adik közelítés. A felső index itt nem hatvány!
- $D$: A főátlója; $L$: A szigorúan alsó háromszögrésze; $U$: A szigorúan felső háromszögrésze. **A források előjelkonvenciója $A=D+L+U$**, tehát az eredeti előjeleket megtartjuk. Ezek az L és U nem az első ZH LU-felbontásának tényezői.

### Vektornormák

$$\|x\|_1=\sum_i|x_i|,\quad \|x\|_2=\sqrt{\sum_i x_i^2},\quad \|x\|_\infty=\max_i|x_i|.$$

Például $x=(-2,3,6)^T$ esetén az értékek rendre 11, 7 és 6.

### Mátrixnormák

| Norma | Kiszámítása |
|---|---|
| $\|A\|_1$ | legnagyobb abszolút oszlopösszeg |
| $\|A\|_\infty$ | legnagyobb abszolút sorösszeg |
| $\|A\|_F$ | az összes elem négyzetösszegének négyzetgyöke |
| $\|A\|_2$ | $\sqrt{\lambda_{\max}(A^TA)}$; szimmetrikus A esetén $\max_i|\lambda_i(A)|$ |

A spektrálsugár $\rho(A)=\max_i|\lambda_i(A)|$. Általában nem egyenlő a 2-es normával, de valós szimmetrikus mátrixnál igen. A spektrálsugár minden mátrixnormánál legfeljebb akkora. Forrás: G7, 4–7. feladat; P 95–106. o.; M 3–5. feladat.

---

## 1. Mátrixnorma, ekvivalencia és illeszkedés (10 pont)

**Forrás:** M 1. feladat, 1. o.; G7 3., 6., 7. feladat; P 3.2.2.

### 1.1. Mit kell bizonyítani?

A norma egy mátrixhoz egy nemnegatív valós számot rendel. Ha egy új normának nevezett kifejezést kapunk, nem elegendő kijelenteni, hogy norma: ellenőrizni kell az axiómákat.

| Axióma | Bizonyítandó |
|---|---|
| Nemnegativitás | $N(A)\ge0$ |
| Definitás | $N(A)=0\iff A=0$ |
| Homogenitás | $N(\alpha A)=|\alpha|N(A)$ |
| Háromszög-egyenlőtlenség | $N(A+B)\le N(A)+N(B)$ |
| Szubmultiplikativitás | $N(AB)\le N(A)N(B)$ |

**Általános algoritmus:** írd fel az új kifejezést minden axióma bal oldalán; bontsd ki definíció szerint; alkalmazd a már ismert norma megfelelő axiómáját; alakítsd vissza az eredményt az új norma jelölésére. A szorzási axiómánál gyakran szükséges egy további becslés. Nem kell konkrét mátrixokat választani: tetszőleges A, B és skalár esetén kell igazolni.

### 1.2. A mintaZH 1(a) megoldása

Adott egy már ismert mátrixnorma $\|\cdot\|$ és egy invertálható T. Az új kifejezés:

$$\|A\|_T=\|T^{-1}\|\,\|TA\|.$$

1. Mindkét tényező nemnegatív, így a szorzatuk is nemnegatív.
2. Mivel T invertálható, $T^{-1}\ne0$, tehát $\|T^{-1}\|>0$. Ezért
   $$\|A\|_T=0\iff\|TA\|=0\iff TA=0\iff A=0.$$
   Az utolsó lépésben balról $T^{-1}$-gyel szorzunk.
3. A skalárt kiemeljük az ismert normából:
   $$\|\alpha A\|_T=\|T^{-1}\|\,\|\alpha TA\|=|\alpha|\|T^{-1}\|\,\|TA\|=|\alpha|\|A\|_T.$$
4. A mátrixszorzás disztributív, majd alkalmazzuk a háromszög-egyenlőtlenséget:
   $$\|A+B\|_T=\|T^{-1}\|\,\|TA+TB\|\le\|T^{-1}\|(\|TA\|+\|TB\|)=\|A\|_T+\|B\|_T.$$
5. A szorzatnál az ismert norma szubmultiplikativitását kétszer használjuk:
   $$\|AB\|_T=\|T^{-1}\|\,\|(TA)B\|\le\|A\|_T\|B\|.$$
   A jobb oldalon még a régi B-norma áll. Az $I=T^{-1}T$ azonosság segít:
   $$\|B\|=\|T^{-1}TB\|\le\|T^{-1}\|\,\|TB\|=\|B\|_T.$$
   Így $\|AB\|_T\le\|A\|_T\|B\|_T$.

Mind az öt axióma teljesül, tehát az új kifejezés mátrixnorma.

### 1.3. Ekvivalencia – általános recept és 1(b)

Két norma ekvivalens, ha vannak A-tól független pozitív $c,C$ konstansok, amelyekre $cN_1(A)\le N_2(A)\le CN_1(A)$ minden A-ra. Nem azt kell bizonyítani, hogy egyenlők.

**Algoritmus:** keresd meg az alsó és felső becslést külön. Használj ismert normaegyenlőtlenséget, majd emeld ki a csak rögzített paraméterektől függő konstansokat.

Alsó becslés: $A=T^{-1}TA$, így
$$\|A\|\le\|T^{-1}\|\,\|TA\|=\|A\|_T.$$
Felső becslés: $\|TA\|\le\|T\|\,\|A\|$, ezért
$$\|A\|_T\le\|T^{-1}\|\,\|T\|\,\|A\|=\operatorname{cond}(T)\|A\|.$$
Összevonva:
$$\boxed{\|A\|\le\|A\|_T\le\operatorname{cond}(T)\|A\|}$$
A két konstans 1 és $\operatorname{cond}(T)$; T rögzített és invertálható, így ezek pozitívak és A-tól függetlenek.

### 1.4. Illeszkedés – általános recept és 1(c)

Az N mátrixnorma illeszkedik a v vektornormához, ha minden A, x esetén $\|Ax\|_v\le N(A)\|x\|_v$.

Ha egy már illeszkedő normánál nagyobb új mátrixnormát kapunk, a becslés automatikusan átvihető. A feladat feltevése az első egyenlőtlenséget adja, az 1(b) a másodikat:
$$\|Ax\|_v\le\|A\|\,\|x\|_v\le\|A\|_T\|x\|_v.$$
Ez pontosan a bizonyítandó állítás.

### 1.5. Speciális paraméter – 1(d)

Ha $\operatorname{cond}(T)=1$, az 1(b) eredményében helyettesítünk:
$$\|A\|\le\|A\|_T\le1\cdot\|A\|.$$
A középső mennyiség csak a két azonos szélső értékkel lehet egyenlő. A két norma tehát megegyezik minden A-ra.

**Tipikus hiba:** az 1(d)-ben nem szükséges T ortogonalitása; a megadott feltétel a kondíciószámra vonatkozik.

---

## 2. Kondíciószám és pozitív definitség (10 pont)

**Forrás:** M 2. feladat, 2. o.; G8 1–3. feladat; P 106–110. o., 20–23. feladat.

A kondíciószám az invertálható A mátrixhoz tartozó lineáris rendszer érzékenységének jellemzője. Definíciója ugyanazon mátrixnormában:
$$\operatorname{cond}_p(A)=\|A\|_p\,\|A^{-1}\|_p.$$

### 2.1. Általános algoritmus: 1-es vagy végtelen kondíciószám

1. Írd fel az $[A\mid I]$ kibővített mátrixot.
2. Az első ZH-n tanult Gauss-eliminációval alakítsd a bal oldalt egységmátrixszá. Minden sorműveletet a jobb oldalon is hajts végre.
3. A jobb oldalon $A^{-1}$ áll. Ha nem kapható egységmátrix, A nem invertálható.
4. Számítsd ki A és az inverz normáját: végtelen normánál soronként, 1-esnél oszloponként add össze az abszolút értékeket, majd válaszd a maximumot.
5. Szorozd össze a két maximumot.

### 2.2. MintaZH 2(a)

$$A=\begin{pmatrix}6&-2&-1\\-2&2&0\\-1&0&2\end{pmatrix}.$$

A Gauss-elimináció konkrét lépései (R az adott sort jelöli):
$$\left[\begin{array}{ccc|ccc}6&-2&-1&1&0&0\\-2&2&0&0&1&0\\-1&0&2&0&0&1\end{array}\right].$$
Az első oszlopban a 6-os pivot alatt nullázunk. $R_2\leftarrow R_2+R_1/3$, $R_3\leftarrow R_3+R_1/6$:
$$\left[\begin{array}{ccc|ccc}6&-2&-1&1&0&0\\0&4/3&-1/3&1/3&1&0\\0&-1/3&11/6&1/6&0&1\end{array}\right].$$
A második oszlopban $R_3\leftarrow R_3+R_2/4$:
$$\left[\begin{array}{ccc|ccc}6&-2&-1&1&0&0\\0&4/3&-1/3&1/3&1&0\\0&0&7/4&1/4&1/4&1\end{array}\right].$$
$R_3\leftarrow4R_3/7$, majd $R_1\leftarrow R_1+R_3$, $R_2\leftarrow R_2+R_3/3$:
$$\left[\begin{array}{ccc|ccc}6&-2&0&8/7&1/7&4/7\\0&4/3&0&8/21&22/21&4/21\\0&0&1&1/7&1/7&4/7\end{array}\right].$$
$R_2\leftarrow3R_2/4$, $R_1\leftarrow R_1+2R_2$, végül $R_1\leftarrow R_1/6$:
$$A^{-1}=\begin{pmatrix}2/7&2/7&1/7\\2/7&11/14&1/7\\1/7&1/7&4/7\end{pmatrix}.$$

A sorösszegek:
$$\|A\|_\infty=\max(6+2+1,2+2+0,1+0+2)=9.$$
Az inverznél rendre $5/7,17/14,6/7$, tehát
$$\boxed{\operatorname{cond}_\infty(A)=9\cdot17/14=153/14.}$$

### 2.3. Általános algoritmus: sajátérték és pozitív definitség

1. Ellenőrizd, hogy $a_{ij}=a_{ji}$ minden i,j-re, vagyis $A=A^T$.
2. Írd fel $A-\lambda I$-t. Csak a főátló elemeiből vonunk ki $\lambda$-t.
3. Számítsd ki a determinánst (célszerű nullát tartalmazó sor vagy oszlop szerint kifejteni).
4. Oldd meg a $\det(A-\lambda I)=0$ karakterisztikus egyenletet. Gyökei A sajátértékei.
5. Valós szimmetrikus A pozitív definit pontosan akkor, ha minden sajátértéke pozitív. A minta kulcsa főminorokat is megenged, de a sajátértékekre a kondíciószám miatt amúgy is szükség van.
6. Szimmetrikus, invertálható A esetén $\operatorname{cond}_2(A)=\max|\lambda_i|/\min|\lambda_i|$. Pozitív definit esetén az abszolútérték elhagyható.
7. Ha A nem szimmetrikus, a G8 3. feladata szerint számítsd ki $A^TA$ sajátértékeit, majd $\operatorname{cond}_2(A)=\sqrt{\lambda_{\max}(A^TA)/\lambda_{\min}(A^TA)}$.

Miért a legkisebb sajátérték szerepel a nevezőben? Az inverz sajátértékei az eredetiek reciprokai, ezért az inverz normáját a legkisebb abszolút sajátérték határozza meg.

### 2.4. MintaZH 2(b)

A mátrix szimmetrikus, hiszen a főátlóra tükrözött elemek egyenlők. A determináns első sor szerinti kifejtése:
$$\begin{aligned}\det(A-\lambda I)&=\begin{vmatrix}6-\lambda&-2&-1\\-2&2-\lambda&0\\-1&0&2-\lambda\end{vmatrix}\\&=(6-\lambda)(2-\lambda)^2-4(2-\lambda)-(2-\lambda)\\&=(2-\lambda)((6-\lambda)(2-\lambda)-5)\\&=(2-\lambda)(\lambda^2-8\lambda+7)\\&=(2-\lambda)(\lambda-1)(\lambda-7).\end{aligned}$$
Innen $\lambda=1,2,7$. Mind pozitív, ezért A pozitív definit. A szélső sajátértékeket m és M jelöli (a Richardson-feladatban is ezek kellenek): $m=1$, $M=7$.
$$\boxed{\operatorname{cond}_2(A)=7/1=7.}$$

---

## 3. Jacobi-iteráció (10 pont)

**Forrás:** M 3. feladat, 3. o.; G9, különösen 3. feladat; P 4.1.2 és 4.2.2 (113., 123. oldaltól).

### 3.1. Az iteráció közös alapja

Ahelyett, hogy egyszerre számítanánk ki a pontos megoldást, egy kezdővektorból újabb és újabb közelítéseket állítunk elő:
$$x^{(k+1)}=Bx^{(k)}+c.$$
B az átmenetmátrix, c a konstans vektor. Az A és b az eredeti egyenletrendszer adatai, B és c a választott módszertől függnek. A konvergencia azt jelenti, hogy az iteráltak a pontos megoldáshoz tartanak.

### 3.2. Általános algoritmus: Jacobi

Az $Ax=b$ egyenletből $(D+L+U)x=b$, majd $Dx=-(L+U)x+b$. A D főátlójában nem lehet nulla, különben a következő felírás nem használható.
$$B_J=-D^{-1}(L+U),\qquad c_J=D^{-1}b.$$
D inverze a főátlóbeli elemek reciprokából áll, így B soronként számolható:
$$ (B_J)_{ij}=\begin{cases}0&i=j\\-a_{ij}/a_{ii}&i\ne j.\end{cases}\qquad (c_J)_i=b_i/a_{ii}.$$

Koordinátás alak (a sorból fejezd ki az átlóhoz tartozó ismeretlent):
$$x_i^{(k+1)}=\frac{b_i-\sum_{j\ne i}a_{ij}x_j^{(k)}}{a_{ii}}.$$
**Minden jobb oldali koordináta a régi vektorból származik.**

### 3.3. Konvergencia bizonyítása – döntési sorrend

- Ha A soronként szigorúan diagonálisan domináns, vagyis $|a_{ii}|>\sum_{j\ne i}|a_{ij}|$ minden sorban, akkor a Jacobi konvergens.
- A tanult további elegendő feltétel, hogy A szimmetrikus pozitív definit és tridiagonális.
- Ha valamely mátrixnormában $\|B_J\|<1$, ez is garantálja a konvergenciát. Próbáld a könnyen számítható sor- vagy oszlopnormát.
- Ha ezek nem alkalmazhatók, számítsd ki $\det(B_J-\lambda I)=0$ gyökeit. A szükséges és elégséges feltétel $\rho(B_J)<1$.

Ha egy norma legalább 1, abból **nem** következik a divergencia. Csak az adott elegendő feltétel nem teljesült.

### 3.4. MintaZH 3(a)

A 2. feladat A mátrixa és $b=(0,0,2)^T$ szerepel. A felbontás:
$$D=\begin{pmatrix}6&0&0\\0&2&0\\0&0&2\end{pmatrix},\quad L=\begin{pmatrix}0&0&0\\-2&0&0\\-1&0&0\end{pmatrix},\quad U=\begin{pmatrix}0&-2&-1\\0&0&0\\0&0&0\end{pmatrix}.$$
$$B_J=\begin{pmatrix}1/6&0&0\\0&1/2&0\\0&0&1/2\end{pmatrix}\begin{pmatrix}0&2&1\\2&0&0\\1&0&0\end{pmatrix}=\begin{pmatrix}0&1/3&1/6\\1&0&0\\1/2&0&0\end{pmatrix},\quad c_J=\begin{pmatrix}0\\0\\1\end{pmatrix}.$$
Ezért a keresett iteráció $x^{(k+1)}=B_Jx^{(k)}+c_J$.

A második sorban $|2|=|-2|$, ezért nem szigorúan diagonálisan domináns. A mátrix nem tridiagonális (az 1,3 és 3,1 pozíció nem nulla). A sornorma $\max(1/2,1,1/2)=1$, az oszlopnorma $3/2$. A Frobenius-norma is nagyobb egynél. A kulcs ezért a spektrálsugarat számítja:
$$\begin{aligned}\det(B_J-\lambda I)&=\begin{vmatrix}-\lambda&1/3&1/6\\1&-\lambda&0\\1/2&0&-\lambda\end{vmatrix}\\&=-\lambda^3+\lambda/3+\lambda/12\\&=-\lambda(\lambda^2-5/12).\end{aligned}$$
A sajátértékek $0,\pm\sqrt{5/12}$; tehát $\rho(B_J)=\sqrt{5/12}<1$. Az iteráció minden kezdővektorból konvergens.

### 3.5. MintaZH 3(b): egy koordinátás lépés

Az eredeti egyenletek:
$$6x_1-2x_2-x_3=0,\quad -2x_1+2x_2=0,\quad -x_1+2x_3=2.$$
Ezekből:
$$x_1^{(k+1)}=(2x_2^{(k)}+x_3^{(k)})/6,\quad x_2^{(k+1)}=x_1^{(k)},\quad x_3^{(k+1)}=1+x_1^{(k)}/2.$$
A kezdővektor $(-2,3,6)^T$. Behelyettesítve:
$$x_1^{(1)}=(2\cdot3+6)/6=2,\quad x_2^{(1)}=-2,\quad x_3^{(1)}=1-2/2=0.$$
$$\boxed{x^{(1)}=(2,-2,0)^T.}$$
Ne használd a frissen kiszámolt 2-t a második koordinátában; az már Gauss–Seidel lenne.

---

## 4. Gauss–Seidel-iteráció és hibabecslés (12 pont)

**Forrás:** M 4. feladat, 4–5. o.; G10 2. feladat; G9 1–3. feladat (hibabecslés); P 4.2.1 és 4.2.3.

### 4.1. Általános algoritmus: átmenetmátrix

Most az alsó háromszögrészhez már az új koordináták tartoznak:
$$(D+L)x^{(k+1)}=-Ux^{(k)}+b.$$
Innen
$$B_S=-(D+L)^{-1}U,\qquad c_S=(D+L)^{-1}b.$$
Nem szükséges külön inverzt számítani. A megoldókulcs módszere: a $[D+L\mid -U\mid b]$ kibővített mátrix bal oldalát alakítsuk egységmátrixszá. Ekkor $[I\mid B_S\mid c_S]$ keletkezik. A bal oldal alsó háromszögmátrix, ezért a műveletek egyszerűek. Feltétel, hogy a főátló nem tartalmaz nullát.

A konvergencia vizsgálata: szigorú soronkénti diagonális dominancia elegendő; a szimmetrikus pozitív definit A önmagában is elegendő (itt nem kell tridiagonalitás). Alkalmazható a $\|B_S\|<1$ feltétel vagy az általános $\rho(B_S)<1$ kritérium is.

### 4.2. MintaZH 4(a)

A 3. feladatban már meghatároztuk D, L, U értékét. A kibővített mátrix:
$$\left[\begin{array}{ccc|ccc|c}6&0&0&0&2&1&0\\-2&2&0&0&0&0&0\\-1&0&2&0&0&0&2\end{array}\right].$$
$R_1\leftarrow R_1/6$, majd $R_2\leftarrow R_2+2R_1$, $R_3\leftarrow R_3+R_1$:
$$\left[\begin{array}{ccc|ccc|c}1&0&0&0&1/3&1/6&0\\0&2&0&0&2/3&1/3&0\\0&0&2&0&1/3&1/6&2\end{array}\right].$$
A második és harmadik sort osztjuk 2-vel. Leolvasható:
$$B_S=\begin{pmatrix}0&1/3&1/6\\0&1/3&1/6\\0&1/6&1/12\end{pmatrix},\qquad c_S=\begin{pmatrix}0\\0\\1\end{pmatrix}.$$
Az iteráció $x^{(k+1)}=B_Sx^{(k)}+c_S$. A sorösszegek $1/2,1/2,1/4$, ezért $\|B_S\|_\infty=1/2<1$. Konvergens minden kezdővektorra. Alternatíva a kulcs szerint: a 2(b)-ben bizonyított pozitív definitség és szimmetria.

### 4.3. Általános algoritmus: koordinátás alak és 4(b)

$$x_i^{(k+1)}=\frac{b_i-\sum_{j<i}a_{ij}x_j^{(k+1)}-\sum_{j>i}a_{ij}x_j^{(k)}}{a_{ii}}.$$
Sorrendben haladunk: az i-edik koordináta előtt kiszámított koordináták frissek, az utána következők még régiek. A minta egyenleteiből:
$$x_1^{(k+1)}=(2x_2^{(k)}+x_3^{(k)})/6,\quad x_2^{(k+1)}=x_1^{(k+1)},\quad x_3^{(k+1)}=1+x_1^{(k+1)}/2.$$
A kezdővektor $(-2,3,6)^T$, így $x_1^{(1)}=2$, $x_2^{(1)}=2$, $x_3^{(1)}=1+2/2=2$.
$$\boxed{x^{(1)}=(2,2,2)^T.}$$

### 4.4. Általános hibabecslési algoritmus (mindhárom iterációhoz)

Ha egy mátrixnorma és a hozzá illeszkedő vektornorma mellett $q=\|B\|<1$, a fixponttétel alapján az a priori becslés:
$$\boxed{\|x^{(k)}-x^*\|\le\frac{q^k}{1-q}\|x^{(1)}-x^{(0)}\|.}$$

- A q az átmenetmátrix normája, **nem A normája**.
- Az $x^{(1)}-x^{(0)}$ különbség az első elmozdulás. Ennek normáját ugyanabban a normában kell kiszámolni (illeszkedő vektornorma).
- A képlet felső korlát; a pontos megoldást nem kell ismerni. A tényleges hiba kisebb is lehet.

Jelöljük $d=\|x^{(1)}-x^{(0)}\|$, $\varepsilon$ a kívánt pontosság. A keresett k-ra:
$$\frac{q^k d}{1-q}<\varepsilon\iff q^k<\frac{\varepsilon(1-q)}d.$$
Ha $0<q<1$, $d>0$, logaritmust véve:
$$k>\frac{\ln(\varepsilon(1-q)/d)}{\ln q}.$$
Az irány megfordul, mert $\ln q<0$. A legkisebb megfelelő nemnegatív egész k-t válaszd; szigorú egyenlőtlenségnél egész küszöb esetén is a következő egész kell. Ellenőrizd k és k−1 értékét behelyettesítéssel. Ha d=0, már a kezdővektor fixpont; ha q=0, egy lépés elegendő.

### 4.5. MintaZH 4(c): lépésszám

$q=1/2$ a 4(a)-ból. Az első lépés a 4(b)-ből:
$$x^{(1)}-x^{(0)}=(4,-1,-4)^T,\quad d=\max(4,1,4)=4.$$
$$\|x^{(k)}-x^*\|_\infty\le\frac{(1/2)^k}{1-1/2}\cdot4=2^{3-k}.$$
A kívánt pontosság: $2^{3-k}<10^{-3}\iff 2^{k-3}>1000$. Mivel $2^9=512$, $2^{10}=1024$, legalább $k-3=10$, tehát $\boxed{k=13}$ lépés garantálja a pontosságot.
Ellenőrzés: k=12 esetén $1/512>0.001$, k=13 esetén $1/1024<0.001$.

**Forráshiba:** M 4(c) köztes képletében a különbségvektor mellett 2-es normaindex jelenik meg, miközben a számítás és a végeredmény végtelen normát használ. Itt következetesen a helyes végtelen normát alkalmazzuk.

---

## 5. Richardson-iteráció (8 pont)

**Forrás:** M 5. feladat, 5. o.; G11 1–3. feladat; P 4.1.5 és 4.2.5 (116., 155. oldaltól).

### 5.1. Általános algoritmus: felírás és konvergencia

$Ax=b$ mindkét oldalát p-vel szorozva, átrendezve:
$$pAx=pb\iff x=(I-pA)x+pb\quad(p\ne0).$$
Az iteráció ebből:
$$x^{(k+1)}=(I-pA)x^{(k)}+pb,\quad B_R(p)=I-pA,\quad c_R(p)=pb.$$

Ha A szimmetrikus pozitív definit, határozd meg a sajátértékeit és jelöld $m=\min\lambda_i$, $M=\max\lambda_i$. A $B_R$ sajátértékei $1-p\lambda_i$. Ez abból látható, hogy $Av=\lambda v$ esetén $(I-pA)v=(1-p\lambda)v$.
A konvergenciához minden i-re $|1-p\lambda_i|<1$. Mivel a sajátértékek pozitívak, ez $0<p<2/\lambda_i$. A legszigorúbb felső korlát a legnagyobb sajátértékből jön:
$$\boxed{0<p<2/M.}$$
A végpontok nem tartoznak bele. Ha A nem szimmetrikus pozitív definit, ezt a speciális tételt nem alkalmazhatod automatikusan; az átmenetmátrix spektrálsugarát kell vizsgálni.

### 5.2. MintaZH 5(a)

A és b azonos a 3–4. feladattal. A 2(b) alapján $m=1,M=7$.
$$B_R(p)=\begin{pmatrix}1-6p&2p&p\\2p&1-2p&0\\p&0&1-2p\end{pmatrix},\qquad c_R(p)=(0,0,2p)^T.$$
A keresett tartomány $\boxed{p\in(0,2/7)}$.

### 5.3. Általános algoritmus: optimális paraméter és hibabecslés

A cél a spektrálsugár minimalizálása. A szimmetrikus B miatt $q=\|B_R(p)\|_2=\rho(B_R(p))$. Az optimális p mellett a két szélső sajátértékhez tartozó tényező egymás ellentettje: $1-pm=-(1-pM)$. Innen:
$$\boxed{p_0=\frac2{M+m},\qquad q_0=\frac{M-m}{M+m}.}$$
A hibabecslésben a 2-es vektornormát használjuk:
$$\|x^{(k)}-x^*\|_2\le\frac{q_0^k}{1-q_0}\|x^{(1)}-x^{(0)}\|_2.$$
Ha nincs kezdővektor megadva, ezt a szimbolikus alakot hagyjuk meg. Ha van, kiszámítjuk az első lépést. Nulla kezdővektornál $x^{(1)}=p_0b$.

### 5.4. MintaZH 5(b)

$$p_0=2/(7+1)=1/4,\qquad q_0=(7-1)/(7+1)=3/4.$$
Ellenőrzésként $B_R(1/4)$ sajátértékei $3/4,1/2,-3/4$.
$$\boxed{\|x^{(k)}-x^*\|_2\le4(3/4)^k\|x^{(1)}-x^{(0)}\|_2.}$$
A feladat nem ad külön kezdővektort, ezért a kulcs nem számít numerikus első elmozdulást.

### 5.5. Sebesség összehasonlítása – 5(c)

Két konvergens egyszerű iteráció aszimptotikus konvergenciájának összehasonlításához az átmenetmátrixok spektrálsugarát használjuk: kisebb spektrálsugár gyorsabb aszimptotikus konvergenciát jelent. Ez nem állítja, hogy minden kezdővektorból minden egyes lépés hibája kisebb.
A 4(a) eredménye és a spektrálsugár normával való becslése:
$$\rho(B_S)\le\|B_S\|_\infty=1/2<3/4=\rho(B_R(p_0)).$$
Tehát a Gauss–Seidel-iteráció gyorsabb. Nem kellett a Gauss–Seidel sajátértékeit külön kiszámítani, mert már a felső korlát is kisebb a Richardson spektrálsugaránál. Különböző normák számszerű összevetése önmagában nem elegendő; itt a spektrálsugárra vonatkozó egyenlőtlenség a döntő.

---

## 6. Függelék – a gyakorlófeladatok kiegészítő módszerei és megoldásai

A Gy 3–4. oldalán szereplő összes feladatot az alábbiakban lefedjük. A már bemutatott módszereket új példán gyakoroljuk, az új bizonyítási technikákat külön kifejtjük.

### F1. Maximum-elemes mátrixnorma bizonyítása

**Hely:** Gy 3. o., 1. témakör; G7, 1. o., 3(a–b), megoldás 9–10. o.

Adott $N(A)=n\max_{i,j}|a_{ij}|$. A mintaZH-val szemben itt nincs egy kész mátrixnorma a definícióban; az elemek abszolútértékeiből kell kiindulni.

**Algoritmus:** jelöld $a=\max|a_{ij}|$, $b=\max|b_{ij}|$. Az összegeket és szorzatokat elemenként becsüld a maximumokkal. A mátrixszorzat minden eleme n tag összege, ezért az n tényező lényeges.

1. $N(A)\ge0$, mert n pozitív, az abszolútértékek nemnegatívak.
2. $N(A)=0\iff\max|a_{ij}|=0\iff$ minden elem nulla, azaz $A=0$.
3. $N(\alpha A)=n\max|\alpha a_{ij}|=|\alpha|N(A)$.
4. $N(A+B)=n\max|a_{ij}+b_{ij}|\le n(a+b)=N(A)+N(B)$.
5. $(AB)_{ij}=\sum_{k=1}^n a_{ik}b_{kj}$, ezért
   $$|(AB)_{ij}|\le\sum_k|a_{ik}||b_{kj}|\le nab.$$
   Maximumot véve és n-nel szorozva $N(AB)\le n^2ab=N(A)N(B)$.

Mind az öt axióma teljesül.

**Illeszkedés bizonyítása Cauchy–Bunyakovszkij–Schwarz-egyenlőtlenséggel.** Ez a G7-ben szereplő új technika: a sor és a vektor skaláris szorzatának négyzetét becsüljük, majd összegezzük.
$$\left|\sum_j a_{ij}x_j\right|^2\le\left(\sum_j a_{ij}^2\right)\left(\sum_jx_j^2\right).$$
Ebből
$$\begin{aligned}\|Ax\|_2^2&=\sum_i\left(\sum_j a_{ij}x_j\right)^2\\&\le\sum_i\sum_j a_{ij}^2\,\|x\|_2^2\\&\le n^2a^2\|x\|_2^2=N(A)^2\|x\|_2^2.\end{aligned}$$
Az utolsó becslésben n² darab elem mindegyikének négyzete legfeljebb $a^2$. Négyzetgyököt vonva $\|Ax\|_2\le N(A)\|x\|_2$, tehát illeszkednek.

### F2. Spektrál- és Frobenius-norma ekvivalenciája és illeszkedése

**Hely:** Gy 3. o., 1. témakör; G7, 2. o., 7(d–e); P 106. o., 19. feladat.

**Algoritmus:** ha az egyik norma maximumot, a másik ugyanazon nemnegatív mennyiségek összegét tartalmazza, használd a maximum–összeg becslést. Itt a közös mennyiségek $A^TA$ sajátértékei.

A G7 7(c) előző eredménye: $\|A\|_F^2=\sum_i\lambda_i(A^TA)$; a 2-es norma definíciója: $\|A\|_2^2=\max_i\lambda_i(A^TA)$. A sajátértékek nemnegatívak, így
$$\|A\|_2^2\le\sum_i\lambda_i(A^TA)=\|A\|_F^2\le n\|A\|_2^2.$$
Négyzetgyökvonás után:
$$\boxed{\|A\|_2\le\|A\|_F\le\sqrt n\|A\|_2.}$$
A két ekvivalenciakonstans 1 és $\sqrt n$.

Az illeszkedéshez az 1. fejezetben használt módszer kell: a 2-es mátrixnormát a 2-es vektornorma indukálja, ezért
$$\|Ax\|_2\le\|A\|_2\|x\|_2\le\|A\|_F\|x\|_2.$$
Ezzel mindkét állítás bizonyított.

### F3. Ortogonális mátrix 2-es normája; szorzás invarianciája

**Hely:** Gy 3. o., 1. témakör; G7 6(b–c), megoldás 15–16. o.; P 104. o.

**Algoritmus:** ortogonális Q esetén $Q^TQ=QQ^T=I$. Először bizonyítsuk a vektorhossz megmaradását, majd használjuk a 2-es indukált mátrixnorma definícióját:
$$\|A\|_2=\sup_{x\ne0}\frac{\|Ax\|_2}{\|x\|_2}.$$
A szuprémum itt a hányados legkisebb felső korlátja. A hányados a vektorhossz változását méri.

$\|Qx\|_2^2=x^TQ^TQx=x^Tx=\|x\|_2^2$, így $\|Qx\|_2=\|x\|_2$. Következésképpen
$$\|Q\|_2=\sup_{x\ne0}\frac{\|x\|_2}{\|x\|_2}=1.$$
$Q^T$ szintén ortogonális, ezért $\|Q^T\|_2=1$.
Bal oldali szorzás:
$$\|QA\|_2=\sup_{x\ne0}\frac{\|Q(Ax)\|_2}{\|x\|_2}=\|A\|_2.$$
Jobb oldali szorzás: a nevezőben $\|x\|_2=\|Qx\|_2$, majd legyen $y=Qx$. Q invertálható, így y befutja az összes nemnulla vektort:
$$\|AQ\|_2=\sup_{x\ne0}\frac{\|A(Qx)\|_2}{\|Qx\|_2}=\sup_{y\ne0}\frac{\|Ay\|_2}{\|y\|_2}=\|A\|_2.$$
Kapcsolat a minta 1(d)-vel: $\operatorname{cond}_2(Q)=1\cdot1=1$, ezért az ott definiált norma is változatlan.

### F4. Mind a négy mátrixnorma kiszámítása

**Hely:** Gy 3. o., 2. témakör; G7, 1. o., 4(c); megoldás 4(c).

$$C=\begin{pmatrix}4&0&-1\\0&4&1\\-1&1&4\end{pmatrix}.$$
**Algoritmus:** a 0. fejezet négy képletét külön alkalmazzuk. A 2-es normánál először vizsgáljuk a szimmetriát.

- Oszlopösszegek: 5, 5, 6. $\|C\|_1=6$.
- Sorösszegek: 5, 5, 6. $\|C\|_\infty=6$.
- Négyzetösszeg: $3\cdot4^2+4\cdot1^2=52$. $\|C\|_F=\sqrt{52}=2\sqrt{13}$.
- C szimmetrikus. Karakterisztikus polinom:
  $$\det(C-\lambda I)=(4-\lambda)((4-\lambda)^2-2).$$
  Sajátértékek: $4,4-\sqrt2,4+\sqrt2$. A legnagyobb abszolútérték $4+\sqrt2$, így $\|C\|_2=4+\sqrt2$.

### F5. 1-es, 2-es és végtelen kondíciószám új mátrixra

**Hely:** Gy 3. o., 2. témakör; G8, 1. o., 2. feladat és Gy kiegészítése.
$$A_g=\begin{pmatrix}3&1&-1\\1&3&1\\-1&1&3\end{pmatrix}.$$
A szimmetria miatt a sor- és oszlopnormák megegyeznek; az inverzre is igaz ez. A 2. fejezet algoritmusával számolunk.

Gauss-elimináció: $[A_g\mid I]$ esetén $R_2\leftarrow R_2-R_1/3$, $R_3\leftarrow R_3+R_1/3$:
$$\left[\begin{array}{ccc|ccc}3&1&-1&1&0&0\\0&8/3&4/3&-1/3&1&0\\0&4/3&8/3&1/3&0&1\end{array}\right].$$
$R_3\leftarrow R_3-R_2/2$ után a harmadik sor $(0,0,2\mid1/2,-1/2,1)$. Osztjuk 2-vel, a fölötte lévő elemeket nullázzuk, majd a második és első pivotot egységessé tesszük:
$$A_g^{-1}=\begin{pmatrix}1/2&-1/4&1/4\\-1/4&1/2&-1/4\\1/4&-1/4&1/2\end{pmatrix}.$$
Mindegyik eredeti abszolút sor- és oszlopösszeg 5, az inverznél 1. Tehát $\operatorname{cond}_1(A_g)=\operatorname{cond}_\infty(A_g)=5$.

A karakterisztikus polinom:
$$\det(A_g-\lambda I)=(4-\lambda)(\lambda^2-5\lambda+4)=(4-\lambda)^2(1-\lambda).$$
A sajátértékek 1, 4, 4; A szimmetrikus pozitív definit, és $\operatorname{cond}_2(A_g)=4$.

### F6. Jacobi: két lépés, hibabecslés és lépésszám

**Hely:** Gy 4. o., 3. témakör; G9, 1. o., 3(a–d), megoldás 6. oldaltól.
$$A_h=\begin{pmatrix}4&-1&0\\-1&4&-1\\0&-1&4\end{pmatrix},\qquad b_h=(3,2,3)^T,\qquad x^{(0)}=0.$$
A 3. és 4. fejezet algoritmusait kombináljuk. A három sorban a diagonális elem 4, a többi abszolút összege 1, 2, 1. Ez szigorú diagonális dominancia, tehát konvergencia.
$$B_J=\begin{pmatrix}0&1/4&0\\1/4&0&1/4\\0&1/4&0\end{pmatrix},\quad c_J=(3/4,1/2,3/4)^T.$$
$q=\|B_J\|_\infty=1/2$. Mátrixos alakban:
$$x^{(1)}=B_J0+c_J=(3/4,1/2,3/4)^T,$$
$$x^{(2)}=B_Jx^{(1)}+c_J=(1/8,3/8,1/8)^T+(6/8,4/8,6/8)^T=(7/8,7/8,7/8)^T.$$
Koordinátás alakban:
$$x_1^{(k+1)}=(3+x_2^{(k)})/4,\quad x_2^{(k+1)}=(2+x_1^{(k)}+x_3^{(k)})/4,\quad x_3^{(k+1)}=(3+x_2^{(k)})/4.$$
Nullákat behelyettesítve az első lépés $3/4,2/4,3/4$. A második lépésben rendre $(3+1/2)/4$, $(2+3/4+3/4)/4$, $(3+1/2)/4$, vagyis mindhárom 7/8.

Hibabecslés: $d=3/4$, tehát
$$\|x^{(k)}-x^*\|_\infty\le\frac{(1/2)^k}{1-1/2}\cdot3/4=\frac32(1/2)^k.$$
A korlát legyen kisebb 0,001-nél: $2^k>1500$. Mivel $2^{10}=1024$ és $2^{11}=2048$, **11 lépés** garantálja a pontosságot.

### F7. Gauss–Seidel: ugyanaz a rendszer

**Hely:** Gy 4. o., 4. témakör; G10, 1. o., 2(a–d), megoldás 4–6. o.

Az F6 A és b adatait használjuk. A G10 az inverzt külön is kiszámítja:
$$D+L=\begin{pmatrix}4&0&0\\-1&4&0\\0&-1&4\end{pmatrix},\qquad (D+L)^{-1}=\begin{pmatrix}1/4&0&0\\1/16&1/4&0\\1/64&1/16&1/4\end{pmatrix}.$$
A jobb oldali tényező $-U$ első sorában a második, második sorában a harmadik elem 1, minden más nulla. Szorzással:
$$B_S=\begin{pmatrix}0&1/4&0\\0&1/16&1/4\\0&1/64&1/16\end{pmatrix},\quad c_S=(3/4,11/16,59/64)^T.$$
$q=\|B_S\|_\infty=\max(1/4,5/16,5/64)=5/16<1$. Ez garantálja a konvergenciát.
Koordinátás lépés zérus kezdővektorból:
$$x_1^{(1)}=3/4,\quad x_2^{(1)}=(2+3/4+0)/4=11/16,\quad x_3^{(1)}=(3+11/16)/4=59/64.$$
A frissen kapott értékek használata miatt más a vektor, mint az F6-ban.
$$\|x^{(k)}-x^*\|_\infty\le\frac{(5/16)^k}{1-5/16}\cdot59/64=\frac{59}{44}(5/16)^k.$$
A logaritmikus algoritmussal vagy egymás utáni hatványokkal: k=6 esetén a korlát kb. 0,001249, k=7 esetén kb. 0,000390. **7 lépés** elegendő.

### F8. Richardson: zérus kezdővektor és numerikus hibakorlát

**Hely:** Gy 4. o., 5. témakör; G11, 1. o., 2(a–d), megoldás 5–6. o.

Az F5 mátrixa és $b=(1,-3,1)^T$. Ott már megkaptuk a sajátértékeket: 1,4,4, tehát $m=1$, $M=4$.
$$B_R(p)=\begin{pmatrix}1-3p&-p&p\\-p&1-3p&-p\\p&-p&1-3p\end{pmatrix},\quad c_R(p)=p(1,-3,1)^T.$$
Az 5. fejezet algoritmusával $0<p<1/2$, $p_0=2/5$, $q_0=3/5$.
A zérus kezdővektor miatt $x^{(1)}=(2/5)b$. Így $d=\|(2/5,-6/5,2/5)^T\|_2=(2/5)\sqrt{11}$. A becslés:
$$\boxed{\|x^{(k)}-x^*\|_2\le\sqrt{11}(3/5)^k.}$$
**Forráshiba:** G11 2(d) megoldásában a nyomtatott utolsó egyszerűsítés nem egyezik a megadott $q$ és $x^{(1)}$ értékével. A fixponttétel szerinti behelyettesítés helyesen $(3/5)^k/(2/5)\cdot(2/5)\sqrt{11}=\sqrt{11}(3/5)^k$. A becslés jele egyenlőtlenség, nem egyenlőség.

### F9. Két átmenetmátrix spektrálsugarának közvetlen összehasonlítása

**Hely:** Gy 4. o., 5. témakör, utolsó kiegészítés. A Gy a 9. előadás 22. oldalát nevezi meg; az előadásfájl nincs a ZIP-ben. A számítást a M 3(a), 4(a), 5(c) és G10 módszereivel végezzük.

Az F5 mátrixához:
$$D+L=\begin{pmatrix}3&0&0\\1&3&0\\-1&1&3\end{pmatrix},\quad -U=\begin{pmatrix}0&-1&1\\0&0&-1\\0&0&0\end{pmatrix}.$$
A $[D+L\mid -U]$ bal oldalán Gauss-eliminációt végzünk. $R_1\leftarrow R_1/3$, $R_2\leftarrow(R_2-R_1)/3$, $R_3\leftarrow(R_3+R_1-R_2)/3$. Az eredmény:
$$B_S=\begin{pmatrix}0&-1/3&1/3\\0&1/9&-4/9\\0&-4/27&7/27\end{pmatrix}.$$
A karakterisztikus determináns az első oszlop szerint könnyen kifejthető:
$$\begin{aligned}\det(B_S-\lambda I)&=-\lambda[(1/9-\lambda)(7/27-\lambda)-16/243]\\&=-\lambda(\lambda^2-10\lambda/27-1/27).\end{aligned}$$
A másodfokú egyenlet gyökei $\lambda=(5\pm2\sqrt{13})/27$, a harmadik sajátérték 0. Ezért
$$\rho(B_S)=\frac{5+2\sqrt{13}}{27}\approx0.4523.$$
Az F8 alapján $\rho(B_R(p_0))=3/5=0.6$. Tehát Gauss–Seidel aszimptotikusan gyorsabb. A pontos spektrálsugár helyett itt nem volna elég a sornorma: $\|B_S\|_\infty=2/3>3/5$, ezért szükséges a fenti sajátérték-számítás.

---

## 7. ZH előtti ellenőrzőlista

| Ha ezt kéri a feladat | Ezt a sorrendet kövesd |
|---|---|
| Mátrixnorma bizonyítása | Öt axióma, különösen szubmultiplikativitás |
| Ekvivalencia | Kétoldali becslés pozitív, rögzített konstansokkal |
| Illeszkedés | $\|Ax\|_v\le\|A\|_m\|x\|_v$; illeszkedő kisebb norma vagy CBS |
| 1-es / végtelen kondíciószám | Inverz, abszolút oszlop- / sorösszegek, két maximum szorzata |
| Pozitív definit és 2-es kondíciószám | Szimmetria, karakterisztikus determináns, sajátértékek, hányados |
| Jacobi | D,L,U; $B_J,c_J$; konvergencia; csak régi koordináták |
| Gauss–Seidel | $[D+L\mid -U\mid b]$; $B_S,c_S$; konvergencia; friss koordináták |
| Hibabecslés | $q=\|B\|<1$, első elmozdulás normája, $q^k d/(1-q)$ |
| Lépésszám | Hibakorlát < tolerancia, logaritmus vagy hatványok, egész k ellenőrzése |
| Richardson | $I-pA,pb$; SPD ellenőrzése; m,M; intervallum; optimális p, q |
| Konvergencia sebessége | Spektrálsugarak összehasonlítása |

### A mintaZH végeredményei egy helyen

| Feladat | Eredmény |
|---|---|
| 1 | Mátrixnorma; $\|A\|\le\|A\|_T\le\operatorname{cond}(T)\|A\|$; illeszkedik; cond(T)=1 esetén azonos |
| 2 | $\operatorname{cond}_\infty=153/14$; sajátértékek 1,2,7; SPD; $\operatorname{cond}_2=7$ |
| 3 | $\rho(B_J)=\sqrt{5/12}$; $x^{(1)}=(2,-2,0)^T$ |
| 4 | $q=1/2$; $x^{(1)}=(2,2,2)^T$; korlát $2^{3-k}$; 13 lépés |
| 5 | $p\in(0,2/7)$; $p_0=1/4$; $q_0=3/4$; Gauss–Seidel gyorsabb |

### Források és hatókör

- `zh2_20251201.pdf`: a 2025. december 1-i második mintaZH, mind az öt feladat.
- `meo_zh2_20251201.pdf`: hivatalos megoldókulcs, 1–5. PDF-oldal.
- `gyakorlat_7.pdf`–`gyakorlat_11.pdf`: feladatok és megoldások; a fejezetekben konkrét feladatszámokkal.
- `Numerikus_modszerek_peldatar.pdf`: 3. fejezet (normák, kondíciószám), 4. fejezet (iterációk), a nyomtatott oldalszámok szerint.
- `num_mod_zh_gyakorlo (1).pdf`: 3–4. oldal összes feladata és kiegészítése. A 9. előadás külön PDF-je nem szerepel a feltöltött ZIP-ben.

A 12–13. gyakorlat, a programozási házi feladat és az első ZH feladatai nem tartoznak a második mintaZH és annak gyakorlólistája által kijelölt feladattípusokhoz, ezért nem bővítettük velük a jegyzetet. A források módszereit megtartottuk; a jelzett nyomdahibáknál a forrásban is szereplő általános képlet alapján számoltunk.
