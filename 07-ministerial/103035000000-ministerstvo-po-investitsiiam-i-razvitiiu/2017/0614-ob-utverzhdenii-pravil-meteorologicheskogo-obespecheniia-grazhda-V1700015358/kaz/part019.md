↑ [Редакцияның толық мәтіні](../kaz.md)

> *Азаматтық авиацияны*  
> *метеорологиялық қамтамасыз*  
> *ету қағидаларына*  
> *8-қосымша*

## SIGMET және AIRMET хабарламаларын құрастыру үшін үлгі

<table>
<tr>
<td rowspan="2">Код элементі</td>
<td rowspan="2">Толық мазмұны</td>
<td colspan="2">Форматы</td>
<td rowspan="2">SIGMET хабарламала рының мысалдары</td>
<td colspan="3" rowspan="2">AIRMET хабарламала рының мысалдары</td>
</tr>
<tr>
<td>SIGMET</td>
<td>AIRMET</td>
</tr>
<tr>
<td>ҰАА/СТА орналасқан орнын көрсетуші</td>
<td>SIGMET/AIRMET хабарламасы қатысты ҰАА немесе СТА қызмет көрсететін ӘҚҚ органының орналасқан орнын көрсетуші</td>
<td>nnnn</td>
<td></td>
<td colspan="4">
UAAA
UATT
UACC
</td>
</tr>
<tr>
<td>Идентификация</td>
<td>Хабарлама ның идентификациясы және реттік нөмірі</td>
<td>SIGMET [n][n]n</td>
<td>AIRMET [n][n]n</td>
<td>
SIGMET 1
SIGMET 01
SIGMET A01
</td>
<td colspan="3">
AIRMET 9
AIRMET 19
AIRMET B19
</td>
</tr>
<tr>
<td>Әрекет ету кезеңі</td>
<td>UTC әрекет ету кезеңін көрсететін «күні - уақыты» тобы</td>
<td colspan="2">VALID nnnnnn/nnnnnn</td>
<td colspan="4">
VALID 101520/101800
VALID 251600/252200
VALID 152000/160000
</td>
</tr>
<tr>
<td>Орналасқан орнын көрсетуші</td>
<td>Бөлетін дефис арқылы хабарлама жолдаушының орналасқан орнын көрсетуші</td>
<td colspan="2">nnnn–</td>
<td colspan="4">
UAAA–
UATT–
UACC–
</td>
</tr>
<tr>
<td>ҰАА/СТА атауы</td>
<td>SIGMET/AIRMET хабарлама бағытталған ҰАА/СТА орналасқан орнын және атауын көрсетуші</td>
<td>
nnnn nnnnnnnnnn
FIR
или
nnnn nnnnnnnnnn
СТА
</td>
<td>
nnnn
nnnnnnnnnn
FIR[/n]
</td>
<td colspan="4">
UAAA ALMATY FIR
UATT AKTOBE СТА
UACC ASTANA FIR
</td>
</tr>
<tr>
<td>Құбылыс</td>
<td>SIGMET/AIRMET шығару себебін атқарушы құбылыстың бейнеленуі</td>
<td>
OBSC TS [GR],
EMBD TS[GR],
FRQ TS [GR],
SQL TS [GR]
TC nnnnnnnnnn PSN
Nnn [nn] немесе Snn[nn]
Wnnn[nn] немесе Ennn[nn]
SEV TURB,
SEV MTW,
SEV ICE,
SEV ICE
(FZRA)
HVY DS,
HVY SS,
VA CLD
RDOACT CLD
</td>
<td>
SFC WIND
nnn/nn[n]MPS
(или SFC WIND nnn/nn[n]KT)
SFC VIS
nnnnM(nn)
ISOL TS [GR]
OCNL TS [GR]
MT OBSC
BKN CLD
nnn/[ABV] nnnnM
(или BKN CLD nnn/[ABV](n)nnnnFT) или BKN CLD SFC[ABV] [n]nnnnFT
OVC CLD
nnn/[ABV]nnnnM
(или OVC CLD nnn/[ABV][n]nnnnFT) или OVC CLD SFC/[ABV]nnnnM (или OVC CLD SFC/[ABV][n]nnnnFT)
ISOL CB
OCNL CB
FRQ CB
ISOL TCU
OCNL TCU
FRQ TCU
MOD TURB
MOD ICE
MOD MTW
</td>
<td>
OBSC TS
OBSC TSGR
EMBD TS
EMBD TSGR
FRQ TS
FRQ TSGR
SQL TS
SQL TSGR
SEV TURB
SEV ICE
SEV ICE (FZRA)
SEV MTW
RDOACT CLD
</td>
<td colspan="3">
SFC WIND 040/40MPS
SFC WIND 310/20KT
SFC VIS 1500M(BR)
ISOL TS
ISOL TSGR
OCNL TS
OCNL TSGR
MT OBSC
BKN CLD 120/900M
(BKN CLD 400/3000FT)
BKN CLD SFC/3000M
BKN CLD
SFC/ABV10000FT
OVC CLD
270/ABV3000M
(OVC CLD
900/ABV10000FT)
OVC CLD SFC/3000M
OVC CLD
SFC/ABV10000FT
ISOL CB
OCNL CB
FRQ CB
ISOL TCU
OCNL TCU
FRQ TCU
MOD TURB
MOD ICE
MOD MTW
</td>
</tr>
<tr>
<td>Бақылана тын немесе болжанатын құбылыс</td>
<td>Ақпарат бақылау мәліметтері болып табылады ма және оның жаңаруы мүмкін бе немесе ол болжам болып табылады ма жайында көрсетуші</td>
<td colspan="2">
OBS [AT nnnnZ]
немесе FCST [AT nnnnZ]
</td>
<td colspan="4">
OBS
OBS AT 1210Z
FCST
FCST AT 1815Z
</td>
</tr>
<tr>
<td>Орналасқан жері</td>
<td>Орналасқан жері (ендік пен ұзақтығы көрсетілген (градустарда және минуттарда)</td>
<td colspan="2">
Nnn[nn] Wnnn[nn] немесе
Nnn[nn) Ennn(nn] немесе
Snn[nn) Wnnn[nn]немесе
Snn[nn) Ennn[nn]
Немесе
N OF Nnn[nn] немесе
S OF Nnn[nn] немесе
N OF Snn[nn] немесе
S OF Snn[nn];
[AND]
W OF Wnnn[nn] немесе
E OF Wnnn[nn] немесе
W OF Ennn[nn] немесе
E OF Ennn[nn]
немесе
N OF Nnn[nn] немесе N OF Snn[nn] AND S OF Nnn[nn]немесе
S OF Snn[nn]
немесе
W OF Wnnn[nn] немесе
W OF Ennn[nn] AND E OF Wnnn[nn] немесе E OF Ennn[nn]
немесе
N OF LINE немесе
NE OF LINE немесе
E OF LINE немесе
SE OF LINE немесе
S OF LINE немесе
SW OF LINE немесе
W OF LINE немесе
NW OF LINE
Nnn[nn] немесе Snn[nn]Wnnn[nn] немесе Ennn[nn] –
Nnn[nn] немесе
Snn[nn] Wnnn[nn], немесе Enn[nn] –
Nnn[nn] немесе
Snn[nn] Wnnn[nn] немесе Ennn[nn]] [–Nnn[nn] немесе
Snn[nn] Wnnn[nn] немесе Ennn[nn]]
[AND N OF LINE немесе
NE OF LINE немесе
E OF LINE немесе
SE OF LINE немесе
S OF LINE или SW OF LINE немесе
W OF LINE немесе
NW OF LINE
Nnn[nn] немесе Snn[nn] Wnnn[nn] немесе Ennn[nn] –
Nnn[nn] немесе Snn[nn] Wnnn[nn] немесе Ennn[nn] [–
Nnn[nn] немесе Snn[nn] Wnnn[nn] немесе Ennn[nn]] [–
Nnn[nn] немесе
Snn[nn] Wnnn[nn] немесе Ennn[nn]]]
немесе
WI Nnn[nn], немесе Snn[nn] Wnn[nn], немесе Enn[nn] –
Nnn[nn], немесе
Snn[nn] Wnn[nn], немесе Enn[nn]]
немесе APRX nnKM WID LINE BTN (немесе nnNM WID LINE BTN) Nnn[nn] немесе
Snn[nn] Wnnn[nn] немесе Ennn[nn]
– Nnn[nn] немесе
Snn[nn] Wnnn[nn] немесе Ennn[nn]
[ – Nnn[nn] немесе
Snn[nn] Wnnn[nn] немесе Ennn[nn]]
[– Nnn[nn] немесе
Snn[nn] Wnnn[nn] немесе Ennn[nn]
немесе ENTIRE FIR
немесе ENTIRE CTA
немесе WI nnnKM (немесе nnnNM) OF TC CENTRE
(тропикалық циклондарға қатысты SIGMET ақпараттары үшін)
(N OF – солтүстікке қарай, NE OF–солтүстік шығысқа қарай, EOF – шығысқа қарай, SE OF – оңтүстік –шығысқа қарай, S OF – оңтүстікке қарай, SW OF – оңтүстік –батысқа қарай, W OF –батыс, NW OF – солтүстік батысқа қарай)
</td>
<td colspan="4">
N4320 W07005
N48 E071
S54 W060
S5330 E06530
N OF N50
S OF N5430
N OF S10
S OF S4530
W OF W155
W OF E15540
E OF W45
E OF E09015
N OF N42 W OF E070
N OF N1515 AND W OF E13530
S OF N45 AND N OF N40
E OF LINE N4255 E07030-N4500 E07800
N OF LINE S2520 W11510 – S2520 W12010
SW OF LINE N50 W005 – N60 W020
SW OF LINE N50 W020 – N45 E010 AND NE OF LINE
N45 W020 – N40 E010
WI N6030 E02550 – N6055 E02500 – N6050 E02630 – N6030 E02550
APRX 50KM WID LINE BTN N64 W017 – N60 W010 –
N57 E010
ENTIRE FIR
ENTIRE CTA
WI 400KM OF TC CENTRE
WI 250NM OF TC CENTRE
</td>
</tr>
<tr>
<td>Деңгейі</td>
<td>Ұшу эшелоны және абсолюттік биіктік</td>
<td colspan="2">
[SFC/]FLnnn немесе[SFC/]nnnnM(немесе [SFC/][n]nnnnFT) немесе FLnnn/nnn немесе
TOP FLnnn, немесе [TOP] ABV FLnnn немесе
[nnnn/]nnnnM (немесе [[n]nnnn/][n]nnnnFT) немесе
[nnnnM/]FLnnn (немесе [[n]nnnnFT/]FLnnn)
немесе
TOP [ABV немесе BLW]FLnnn
(тропикалық циклондарға қатысты SIGMET ақпараттары үшін)
</td>
<td colspan="4">
FL180
SFC/FL070
SFC/3000M
SFC/10000FT
FL050/080
TOP FL390
ABV FL250
TOP ABV FL100
3000M
2000/3000M
8000FT
6000/12000FT
2000M/FL150
10000FT/FL250
TOP FL500
TOP ABV FL500
TOP BLW FL450
</td>
</tr>
<tr>
<td>Ауысу немесе күтілетін ауысу</td>
<td>Ауысу немесе күтілетін ауысу (бағыты мен жылдамдығы) компасты 16 румбалардың бірі немесе стационарлық орналасқан жері</td>
<td colspan="2">
MOV N [nnKMH] немесе MOV NNE [nnKMH] немесе
MOV NE [nnKMH] немесе MOV ENE [nnKMH] немесе MOV E [nnKMH] немесе MOV ESE [nnKMH] немесе MOV SE [nnKMH] немесе MOV SSE [nnKMH немесе MOV S [nnKMH] немесе MOV SSW [nnKMH немесе MOV SW [nnKMH] немесе MOV WSW [nnKMH] немесе MOV W [nnKMH] немесе MOV WNW [nnKMH] немесе
MOV NW [nnKMH] немесе MOV NNW [nnKMH]
(немесе MOV N [nnKT] немесе MOV NNE [nnKT] немесе MOV NE [nnKT] немесе MOV ENE [nnKT] немесе
MOV E [nnKT] немесе
MOV ESE [nnKT] немесе
MOV SE [nnKT] немесе MOV SSE [nnKT] немесе
MOV S [nnKT] немесе
MOV SSW [nnKT] немесе
MOV SW [nnKT] немесе
MOV WSW [nnKT] немесе
MOV W [nnKT] немесе MOV WNW [nnKT] немесе
MOV NW [nnKT] немесе MOV NNW [nnKT]) немесе STNR
</td>
<td colspan="4">
MOV SE
MOV NNW
MOV E 40KMH
MOV E 20KT
MOV WSW 20KT
STNR
</td>
</tr>
<tr>
<td>Қарқындылықтың өзгеруі</td>
<td>Қарқындылықтың күтілетін өзгерісі</td>
<td colspan="2">
INTSF немесе
WKN немесе
NC
</td>
<td colspan="2">
INTSF
WKN
NC
</td>
<td colspan="2"></td>
</tr>
<tr>
<td>Болжанатын уақыт</td>
<td>Құбылыстың болжамды уақытын көрсету</td>
<td>FCST AT nnnnZ</td>
<td>___</td>
<td colspan="2">FCST AT 2200Z</td>
<td colspan="2">___</td>
</tr>
<tr>
<td>Болжанатын орналасқан жері</td>
<td>SIGMET хабарламасының қолданылу кезеңінің ауа болжамының күтілетін орналасқан жері</td>
<td>
Nnn[nn] Wnnn[nn] немесе
Nnn[nn] Ennn[nn] немесе
Snn[nn] Wnnn[nn] немесе
Snn[nn] Ennn[nn]
немесе
N OF Nnn[nn] немесе
S OF Nnn[nn] немесе
N OF Snn[nn] немесе
S OF Snn[nn]
[AND]
W OF Wnnn[nn] немесе
E OF Wnnn[nn] немесе
W OF Ennn[nn] немесе
E OF Ennn[nn]
немесе
N OF Nnn[nn] немесе
N OF
Snn[nn] AND S OF
Nnn[nn] немесе
S OF
Snn[nn] немесе
W OF Wnnn[nn] немесе W
OF Ennn[nn] AND E OF
Wnnn[nn] немесе
E OFEnnn[nn]
немесе
N OF LINE немесе
NE OF
LINE немесе
E OF LINE
немесе
SE OF LINE немесе
S OF LINE немесе
SW OF
LINE немесе
W OF LINE
немесе
NW OF LINE
Nnn[nn] немесе
Snn[nn]
Wnnn[nn] немесе
Ennn[nn] –
Nnn[nn] немесе
Snn[nn]
Wnnn[nn] немесе
Ennn[nn]
[– Nnn[nn] немесе
Snn[nn]
Wnnn[nn] немесе
Ennn[nn]]
[AND N OF LINE немесе
NE OF LINE немесе
E OF
LINE немесе
SE OF LINE
немесе
S OF LINE немесе
SW
OF LINE немесе
W OF
LINE немесе
NW OF
LINE Nnn[nn] немесе
Snn[nn] Wnnn[nn] немесе
Ennn[nn] – Nnn[nn] немесе
Snn[nn] Wnnn[nn] немесе
Ennn[nn] [– Nnn[nn] немесе
Snn[nn] Wnnn[nn] немесе
Ennn[nn]]]
немесе
WI Nnn[nn] немесе
Snn[nn] Wnnn[nn немесе
Ennn[nn] –
Nnn[nn] немесе
Snn[nn]
Wnnn[nn] немесе
Ennn[nn] –
Nnn[nn] немесе
Snn[nn]
Wnnn[nn] немесе
Ennn[nn] –
Nnn[nn] немесе
Snn[nn]
Wnnn[nn] немесе
Ennn[nn]]
немесе
APRX nnKM WID LINE
BTN (nnNM WID LINE BTN)
Nnn[nn] немесе
Snn[nn]
Wnnn[nn] немесе
Ennn[nn]
– Nnn[nn] немесе
Snn[nn]
Wnnn[nn] немесе
Ennn[nn]
[ – Nnn[nn] немесе
Snn[nn]
Wnnn[nn] немесе
Ennn[nn]]
[ – Nnn[nn] немесе
Snn[nn]
Wnnn[nn] немесе
Ennn[nn]]
немесе
ENTIRE FIR
немесе
ENTIRE FIR
немесе
ENTIRE CTA
немесе
TC CENTRE PSN
Nnn[nn] немесе Snn[nn]
Wnnn[nn] немесе Ennn[nn]
тропикалық циклондарға қатысты SIGMET хабарламалары)
немесе
NO VA EXP
(жанартау күліне қатысты SIGMET хабарламалары үшін)
</td>
<td>___</td>
<td colspan="2">
N30 W170
N OF N30
S OF S50 AND W OF E170
S OF N46 AND N OF N39
NE OF LINE N35 W020 –
N45 W040
SW OF LINE N48 W020 –
N43 E010 AND NE OF
LINE N43 W020 – N38
E010
WI N20 W090 – N05 W090
– N10 W100 – N20 W100
– N20 W090
APRX 50KM WID LINE
BTN N64 W017 – N57
W005 – N55 E010 – N55
E030
ENTIRE FIR
ENTIRE FIR/UIR
ENTIRE CTA
TC CENTRE PSN N2740
W07345
NO VA EXP
</td>
<td colspan="2"></td>
</tr>
<tr>
<td>Элеметтердің қайталануы</td>
<td>Жанартау күлдің немесе тропикалық циклонның бұлтына қатысты SIGMET хабарламасына енгізілген элементтердің қайталануы,</td>
<td>[AND] РПИ шегінде біруақытта болатын жанартау күлінің немесе тропикалық циклонның екі орталығы үшін пайдаланылады</td>
<td>____</td>
<td colspan="2">AND</td>
<td colspan="2"></td>
</tr>
<tr>
<td colspan="8">НЕМЕСЕ</td>
</tr>
<tr>
<td>SIGMET хабарламасын жою AIRMET</td>
<td>SIGMET хабарламасын жою AIRMET оның идентификациясын көрсете</td>
<td>
CNL SIGMET
[n][n] n nnnnnn/nnnnnn немесе
CNL SIGMET
[n][n] n nnnnnn/nnnnnn
VA MOV TO nnnn FIR
</td>
<td>
CNL AIRMET
[n][n] n
nnnnnn/nnnnnn
</td>
<td colspan="3">
CNL SIGMET 2
211300/211700
CNL SIGMET A13
251030/251430
VA MOV TO
YUDO FIR
</td>
<td>
CNL AIRMET 05
151520/151800
</td>
</tr>
</table>

> *Азаматтық авиацияны*  
> *метеорологиялық қамтамасыз*  
> *ету қағидаларына*  
> *9-қосымша*

## Ашық мәтін нысанында бағдарлар, ұшу аудандары бойынша ауа райы болжамдарының үлгілері

<a id="para_1"></a>

1. Ашық мәтіндегі КШҰҚ бойынша бағдар бойынша ауа райы болжамы:

   КҮНІ __________

   AK «Летный центр Тянь-Шань»

   ТЙН 3201 МИ 209

   БАЙСЕРКЕ - МЕЖДУРЕЧИНСКИЙ ШИЕН – ҚЫСТАҚ

   0600-1200 ЖОҒАРЫ ҚЫСЫМ АЛАҢЫНА СТАЦИОНАРЛЫҚ ФРОНТТЫҢ ӘСЕРІ

   БИІКТІГІ ТЕҢІЗДІҢ ОРТАША ДЕҢГЕЙІМЕН КӨРСЕТІЛГЕН

   ЖЕЛДІҢ БОЛЖАМЫ/М/СЕК/ 600-1000 1500-2000 3000 4500

   БИІКТІК БОЙЫНША И Т-РЫ /C НСТ 05-12 НСТ 05-5 270 07-11 270 07-20

   ЖЕРДЕГІ ЖЕЛ 040-13М/С ВИД 5000М БУДАҚ

   ТАРАҒАН СК 1800/3000М ТЕҢІЗДІҢ ОРТА ДЕҢГЕЙІ

   ЖЫРТЫЛҒАН ВСПС ЖЕР ҚАБАТЫНЫҢ ОРТАША ТУРБ /4000М

   Г/П/О Р МИН 774ММ=

   МЕЖДУРЕЧИНСКИЙ ШИЕН /БОЛЖАУ/ 0300-0900 060-13 М/С

   ТҮРІ 5000М БУДАҚ АШЫЛҒАН 0500М ЖЫРТЫЛҒАН 3000М=

   БАЙСЕРКЕ /БОЛЖАУ/ 0300-0900 040 06М/С ВИД 3000М БУДАҚ

   ТАРАҒАН 0500М ШАШЫРАҢҚЫ 3000М =

   UAAR 210200Z 2103/2112 04005MPS 3000 BR SCT030 BKN100

   TEMPO 2103/2105 0800 FZFG=

   КЕЗЕКШІ СИНОПТИК ___________

   ТАПСЫРЫЛДЫ _______________

   КВС________________ УАҚЫТЫ_________

<a id="para_2"></a>

2. ЖДП аймағы бойынша ауа райы болжамы

   СЕКТОР А / Тегістік /

   0900-1500 ЖОҒАРЫ ҚЫСЫМ АЛАҢЫ

   СТАЦИОНАРЛЫҚ ФРОНТТЫҢ ӘСЕРІ

   БИІКТІГІ ТЕҢІЗДІҢ ОРТАША ДЕҢГЕЙІМЕН КӨРСЕТІЛГЕН

   ЖЕЛДІҢ БОЛЖАМЫ /М/СЕК/ 600-1000 1500-2000

   БИІКТІК БОЙЫНША Т-РА НСТ 05-4 НСТ 05-5

   ТҮРІ 5000М БУДАҚ ШАШЫРАҢҚЫ СК 0600/3000М ЖЕР ҮСТІ

   ЖЫРТЫЛҒАН ВСПС ЖЕР ҚАБАТЫНЫҢ ОРТАША ТУРБ/3000М Р МИН 771ММ

   БАЛХАШ-САЯК УЧАСКЕСІНДЕ ШАШЫРАҢҚЫ СК 0300/3000М ҮСТІНДЕ ПОВ ЖЕРДЕ

   Р МИН 775ММ

   СРОКЕ 1200-1500 АЛМАТЫ Р20 КМ 1000М ТҮТІН =

   СЕКТОР B F / 2000м дейінгі биіктік таулар/

   0900-1500 ЖОҒАРЫ ҚЫСЫМ АЛАҢЫ СТАЦИОНАРЛЫҚ ФРОНТТЫҢ ӘСЕРІ

   БИІКТІГІ ТЕҢІЗДІҢ ОРТАША ДЕҢГЕЙІМЕН КӨРСЕТІЛГЕН

   ЖЕЛДІҢ БОЛЖАМЫ /М/СЕК/ 600-1000 1500-2000 3000 4500

   БИІКТІК БОЙЫНША ТУРБ /C НСТ 05-4 НСТ 05-5 270 07-11 270 07-18

   ТҮР 5000М БУДАҚ ШАШЫРАҢҚЫ СК 1800/3000М НАД УР МОРЯ

   ЖЫРТЫЛҒАН ВСПС ЖЕР ҚАБАТЫНЫҢ ОРТАША ТУРБ /4000М

   Г/П/О Р МИН 771ММ

   СРОКЕ 1200-1500 АЛМАТЫ Р20 КМ 1000М БУДАҚ ТҮТІН =

   СЕКТОР C D / 2000м тау биік /

   0900-1500 ЖОҒАРЫ ҚЫСЫМ АЛАҢЫ ТҰРАҚТЫ БАҒЫТТЫҢ ӘСЕРІ

   БИІКТІГІ ТЕҢІЗДІҢ ОРТАША ДЕҢГЕЙІМЕН КӨРСЕТІЛГЕН

   ЖЕЛ БОЛЖАМЫ /М/СЕК/ 600-1000 1500-2000 3000 4500

   БИІКТІК БОЙЫНША ТУРБ /C НСТ 05-4 НСТ 05-5 270 07-11 270 07-18

   ТҮР 8000М ШАШЫРАҢҚЫ СК 2200/3500М ТЕҢІЗ ҮСТІ ДЕҢГЕЙІНЕН

   ЖЫРТЫЛҒАН ВСПС ЖЕР ҚАБАТЫНЫҢ ОРТАША ТУРБ /4000М

   Г/П/О Р МИН 771MМ

   СРОКЕ 1200-1500 АЛМАТЫ Р20 КМ 1000М БУДАҚ ТҮТІН =

   КЕЗЕКШІ СИНОПТИК _____________

<a id="para_3"></a>

3. Авиациялық химиялық жұмыстар үшін ауа райы болжамы(АХЖ):

   КҮН _________

   ККА 1211 ҚАЗАВИА УПЛА008

   ҮШАРАЛ Р – 25

   0000-0600 ЖОҒАРЫ ҚЫСЫМ АЛАҢЫ

   СУЫҚ БАҒЫТТЫҢ ӘСЕРІ

   БИІКТІГІ ТЕҢІЗДІҢ ОРТАША ДЕҢГЕЙІМЕН КӨРСЕТІЛГЕН

   ЖЕЛ БОЛЖАМЫ /М/СЕК/ 600-1000 1500-2000 3000 4500

   БИІКТІК БОЙЫНША ТУРБ/C НСТ 05+21 НСТ 05+20 240 07+11 240 10 -1

   ЖЕРДЕГІ ЖЕЛ 040-10М/С БҰЛТ КЕЗІНДЕ 260-15М/С ВИД 10КМ ОШАҒЫ

   ІШКІ/МАСС СИРЕК БҰЛТТАР КД 1800/10000М НАД УР МОРЯ

   ЖЫРТЫЛҒАН ВСПС ОРТАША ТУРБ ЖЕР ҚАБАТЫ/4000М

   НӨЛЬ 4100М

   Г/П/ЖОҒАРЫ 1800М ЖАБЫҚ

   Т МАХ +28 °С Т МИН +20 °С Р МИН 751 ММ=

   ҮШАРАЛ /БАҒДАР /0000-0600 240 10 М/СЕК ВИД 10 КМ

   ШАШЫРАҒАН КД 800М ВРЕМ 0200-1000 НЕУС 15М/С БҰЛТ ДАУЫЛ =

   КЕЗЕКШІ СИНОПТИК ______________

   ТАПСЫРЫЛДЫ ____________

> *Азаматтық авиацияны*  
> *метеорологиялық қамтамасыз*  
> *ету қағидаларына*  
> *10-қосымша*

## Ағылшын тілінде әуеайлақ бойынша ескертулер жасау үлгісі (AD WRNG)

<table>
<tr>
<td>Код элементі</td>
<td>Толық мазмұны</td>
<td>Нысан</td>
<td>Мысал</td>
</tr>
<tr>
<td>Орналасу жерінің көрсеткіші</td>
<td>Әуеайлақтың орналасу жерінің көрсеткіші</td>
<td>nnnn</td>
<td>UAAA</td>
</tr>
<tr>
<td>Хабарламаның түрін сәйкестендіру</td>
<td>Хабарламаның түрі және реттік нөмірі</td>
<td>AD WRNG [n]n</td>
<td>AD WRNG 2</td>
</tr>
<tr>
<td>Әрекет ету мерзімі</td>
<td>Әрекет ету мерзімінің күні және мерзімі (UTC)</td>
<td>VALID nnnnnn/nnnnnn</td>
<td>
VALID
210830/211230
</td>
</tr>
<tr>
<td colspan="4">Әеуайлақ бойынша ескертуді жою тәртібі үлгінің соңында көрсетілген</td>
</tr>
<tr>
<td>Құбылыс (осы Қағидалардың 337 тармағына. сәйкес бір құбылыс немесе ауа райы құбылыстарының үйлесімділігі)</td>
<td>Әуеайлақ бойынша ескерту шығару негіздейтін құбылыстардың сипаттамасы</td>
<td>
[HVY]TS немесе GR, немесе
[HVY]SN [nnCM], немесе [HVY]FZRA, немесе [HVY]FZDZ,
RIME,
[HVY]SS, немесе [HVY]DS, немесе SA,
немесе DU, немесе,
SFC WSPD nn[n]MPS MAXnn[n], немесе
(SFC WSPD nn[n]KT
MAX nn[n]), немесе
SFC WINDnnn/nn[n]MPS MAXnn[n], немесе
(SFC WIND nnn/nn[n]KT
MAX nn[n]), немесе
SQ, немесе FROST, немесе
VA[DEPO],
немесе TOX CHEM, немесе еркін мәтін 32 белгіге дейін
</td>
<td>
VRB17MPS TSSQSFC WSPD 20MPS
HVY SN 25CM
SFC WSPD 20MPS MAX30
</td>
</tr>
<tr>
<td>Бақыланатын немесе болжанатын құбылыс</td>
<td>Бұл ақпараттың бақылау деректері екенін және оны жаңарту көзделгенін немесе оның болжам екенін көрсету</td>
<td>OBS [ATnnnnZ], немесе FCST</td>
<td>
OBS AT1200Z
FCST
</td>
</tr>
<tr>
<td>Қарқындылықтың өзгеруі</td>
<td>Қарқындылықтың күтілетін өзгерісі</td>
<td>INTSF, немесе WKN, немесе NC</td>
<td>INTSF, WKN, NC</td>
</tr>
<tr>
<td colspan="4">немесе</td>
</tr>
<tr>
<td>Әуеайлақ бойынша ескертуді жою</td>
<td>Оның сәйкестендіруін көрсете отырып, әуеайлақ бойынша ескертуді жою</td>
<td>
CNL AD WRNG [n]n
nnnnn/nnnnnn
</td>
<td>CNLAD WRNG 2 210800/211200</td>
</tr>
<tr>
<td colspan="4">
Мысал:
UAAA AD WRNG 2 VALID 211000/211400 - HVY SN 25CM
FCST NC=
Алматы әуеайлағы бойынша 2-ескерту, 21 күні 10.00 UTC бастап 14.00 UTC дейін күші бар: қатты қар болжанады, қабатының биіктігі 25 сантиметр, қарқындылық өзгеріссіз ,
</td>
</tr>
</table>

> *Азаматтық авиацияны*  
> *метеорологиялық қамтамасыз*  
> *ету қағидаларына*  
> *11-қосымша*

## Ағылшын тілінде әуеайлақта желдің ауысуы туралы ескертулерді және хабарландыруды жасау үлгісі (WS WRNG)

<table>
<tr>
<td>Код элементі</td>
<td>Толық мазмұны</td>
<td colspan="3">Нысаны</td>
<td colspan="2">Мысал (дар)</td>
</tr>
<tr>
<td>Орналасу жерінің көрсеткіші</td>
<td>Әуеайлақтың орналасу жерінің көрсеткіші</td>
<td colspan="3">nnnn</td>
<td colspan="2">UAAA</td>
</tr>
<tr>
<td>Хабарламаның түрін сәйкестендіру</td>
<td>Хабарламаның түрі және реттік нөмірі</td>
<td colspan="3">WS WRNG [n] n</td>
<td colspan="2">WS WRNG 1</td>
</tr>
<tr>
<td>Жасау уақыты және әрекет ету мерзімі</td>
<td>Шығу күні және уақыты, қай уақытта қоданылады, UTC әрекет ету мерзімі</td>
<td colspan="3">
nnnnnn [VALID TL nnnnnn] немесе
[VALID nnnnnn/nnnnnn]
</td>
<td colspan="2">
211230 VALID TL 211330
221200 VALID 221215/221315
</td>
</tr>
<tr>
<td colspan="3">Желдің ауысуы туралы ескерту мен хабарламаны жою тәртібі</td>
<td colspan="4"></td>
</tr>
<tr>
<td>Құбылыс</td>
<td>Құбылысты және оның орналасқан жерін сәйкестендіру</td>
<td colspan="4">
(MOD) немесе
(SEV) WS IN APCH; немесе (MOD) немесе
(SEV) WS (APCH) RWYnnn, немесе
(MOD), немесе
(SEV) WS IN CLIMB-OUT, немесе (MOD), немесе
(SEV) WS CLIMB-OUT, (RWYnnn), немесе
MBST IN APCH, немесе
MBST[APCH]RWYnnn,
немесе
MBST IN CLIMB-OUT, немесе
MBST CLIMB-OUT RWYnnn
</td>
<td>
WS IN APCH RWY05,
MOD WS RWY23,
WS IN CLIMB-OUT,
SEV WS IN CLIMB-OUT,
MBST APCH RWY05,
MBST IN CLIMB-OUT
</td>
</tr>
<tr>
<td>Бақыланатын, хабарламаның немесе болжанатын құбылыс</td>
<td>Құбылыс бақыланатын немесе ол туралы хабарланатын, немесе болжанатын, немесе оның жалғасуы күтілетін туралы көрсеткіш</td>
<td colspan="4">REP AT nnn nnnnnnnn, немесе OBS (AT nnnn), немесе FCST</td>
<td>
REP AT1510 B747
OBS AT1205
FCST
</td>
</tr>
<tr>
<td>Құбылыс туралы толық ақпарат</td>
<td>Желдің ауысуы туралы, оның идентификациясын көрсете отырып, ескертулерді жою</td>
<td colspan="4">
SFC WIND: nnn/nnMPS
nnnM -WIND: nnn/nnMPS,
немесе
nnKMH LOSS nnKM FNA RWYnn
немесе
nnKMH GAIN nnKM FNA RWYnn
</td>
<td>
SFC WIND: 320/05MРS
60M- WIND: 360/13MРS
500M–WIND: 360/20MPS
60KMH LOSS 4KM
FNA RWY13
(30KT LOSS 2NM
FNA RWY13)
</td>
</tr>
<tr>
<td colspan="3">Немесе</td>
<td colspan="5"></td>
</tr>
<tr>
<td>Желдің ауысуы туралы ескертуді жою</td>
<td>Әуеайлақ бойынша ескертулерді жою, оның қарқындылығын көрсете отырып</td>
<td colspan="2">
CNL WS WRNG n
nnnnnn/nnnnnn
</td>
<td colspan="4">
CNL WS WRNG 1
211230/211330
</td>
</tr>
<tr>
<td colspan="9">
Мысалы:
UAAA WS WRNG 1 211130 VALID 211230/211330- SEV WS IN CLIMB-OUT FCST
Алматыда желдің ауысуы туралы 21 күні UTC бойынша 11.30 шығарылған 1-нөмірлі ескерту жасалды, әсер ету кезеңі UTC бойынша 12.30-дан 13.30-ға дейін, желдің қатты ауысуы биіктік алу кезінде байқалады.
</td>
</tr>
</table>

> *Азаматтық авиацияны*  
> *Метеорологиялық қамтамасыз*  
> *ету қағидаларына*  
> *12-қосымша*

## Жанартау күлі мен тропикалық циклон туралы консультативтік ақпаратты, SIGMET және AIRMET ақпаратын қоса авиациялық метеорологиялық болжамдарды, ескертулерді тарату тәртібі

<table>
<tr>
<td>Болжам түрі</td>
<td>аймақ/болжам жасаудың әуе кеңістігі</td>
<td>Ұшуды жоспарлаудың кезеңі</td>
<td>Болжамды дайындауға/шығаруға жауапкершілік</td>
</tr>
<tr>
<td>TAF</td>
<td>Әуеайлақ</td>
<td>Ұшу алдындағы және ұшуда</td>
<td>ӘМО</td>
</tr>
<tr>
<td>Қонуға болжам («тренд»)</td>
<td>Әуеайлақ</td>
<td>Ұшудағы</td>
<td>ӘМО</td>
</tr>
<tr>
<td>Ұшуға арналған болжам</td>
<td>ҰҚЖ кешені</td>
<td>Ұшу алдындағы</td>
<td>ӘМО</td>
</tr>
<tr>
<td>Ерекше құбылыстар ауа райы болжамы, биіктіктегі жел және температура болжамы және т.б. болжамдар ДАБО</td>
<td>Ұшуды жүргізу үшін пайдаланатын бағыты, аймағы немесе эшелондар</td>
<td>Ұшу алдындағы және ұшуда</td>
<td>ДАБО</td>
</tr>
<tr>
<td>Кіші эшелондардағы бағыт және ұшу аудандарының ауа райы жағдайының болжамы</td>
<td>Жер бетінен ҰЭ 100 дейінгі қабатта (таулы аудандарда ҰЭ 150 немесе жоғары) ұшуды жүргізу үшін пайдаланатын бағыты, аймағы немесе эшелондар</td>
<td>Ұшу алдындағы және ұшуда</td>
<td>МБО</td>
</tr>
<tr>
<td>
SIGMET
ақпараты
</td>
<td>ҰАА немесе диспетчерлік аудан ұшуды жүргізу үшін пайдаланатын барлық эшелондар қамтылады</td>
<td>Ұшу алдындағы және ұшуда</td>
<td>МБО</td>
</tr>
<tr>
<td>AIRMET ақпараты</td>
<td>ҰАА немесе диспетчерлік аймақ немесе оның аймақ ішіндегі ҰЭ 100 (таулы аудандарда ҰЭ 150 немесе жоғары) дейінгі ұшудың барлық эшелондары қамтылады</td>
<td>Ұшу алдындағы және ұшуда</td>
<td>МБО</td>
</tr>
<tr>
<td>Әуеайлақ бойынша ескерту</td>
<td>Әуеайлақ /жер бетіне жақын метеорологиялық жағдайлар</td>
<td>(Әуеайлақтық құрылымдарға, тұрақта тұрған әуе кемелеріне арналған) қолданылмайды</td>
<td>ӘМО</td>
</tr>
<tr>
<td>Желдің ауысуы туралы ескерту</td>
<td>ҰҚЖ мен 500 м 1600 фут немесе қажетінше жоғары деңгей арасында қону /ұшуға кірудің бағыты мен әуеайлағы</td>
<td>Ұшудағы</td>
<td>ӘМО</td>
</tr>
<tr>
<td>Жанартау күлі бойынша консультативтік ақпарат</td>
<td>Вулкандық күлдің бұлтпен қамтылған аймағы</td>
<td>Ұшу алдындағы және ұшуда</td>
<td>VAAC</td>
</tr>
<tr>
<td>Тропикалық циклон бойынша консультативтік ақпарат</td>
<td>Тропикалық циклонмен қамтылған аймағы</td>
<td>Ұшу алдындағы және ұшуда</td>
<td>TCAC</td>
</tr>
</table>
