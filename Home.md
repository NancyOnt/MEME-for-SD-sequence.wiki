Welcome to the MEME-for-SD-sequence wiki!

Revisa el documento en el archivo de office en:
[[/Users/NancyOnt/Documents/LeonMtz/RiboswitchTiamina/Tutorales/ReporteLongitudes_seq-reg/Reporte_de_Terminadores_y_secuencias_SD-antiSD.pdf]]	

**Comparación de longitudes en la región que contiene a la plataforma de expresión**

Se realizó un análisis en las UTR's del riboswitch de Tiamina de 7 Firmicutes y 15 Gammaproteobacterias  y se compararon las longitudes de la región de regulación: del final de la secuencia aptamero al extremo 3' no codificante de la UTR (Gráfica “longitud de la región de regulación”).

Se sabe que el mecanismo de terminación transcripcional es un mecanismo preferente en bacterias gram negativas (Firmicutes). A diferencia en el caso de bacterias gram positivas (Gammaproteobacterias) se presentan mecanismos a nivel transcripcional y a nivel traduccional [Barrick and Breaker, 2007]. 

Como una aproximación inicial a la búsqueda del mecanismo de regulación se compararon las longitudes de la región 3' posterior a la secuencia aptamero del riboswitch de Tiamina (región de regulación). Se esperaba ver una notable diferencia en las longitudes de las secuencias de los dos grupos filogenéticos, que pudiera estar relacionado al mecanismo de regulación de Atenuación Transcripcional (términador transcripcional1) o Bloqueo del inicio de la Traducción (secuencia secuestrador de la secuencia Shine-Dalgano, anti-SD).

El supuesto era que aquellos riboswitches regulados por una secuencia anti-SD deberían ser muy cercanos al extremo 3' de la secuencia de regulación y por tanto serían secuencias de regulación cortas y que las regiones de regulación que presentan un terminador transcripcional serían más largas.

Lo que se observa en la gráfica “longitud de la región de regulación” es una mediana de 90 con un máximo de 163 nucleótidos (COG0422 de Alicyclobacillus acidocaldarius) de longitud de la región de regulación en el caso de Firmicutes y una mediana de 84 con un máximo de 284 nucleótidos (operón de Tiamina de Aeromonas  hydrophila) de la longitud de la región de regulación en el caso de las Gammaproteobacterias.
Considerando estos datos se concluyo que lno hay diferencia en las longitudes de las regiones de regulación entre los dos filos. Casi todas las regiones de regulación caen en una longitud de 100 nucléotidos o menos.

Búsqueda de términadores transcripcionales y secuencias anti-SD

Para la búsqueda de términadores transcripcionales se utilizó la herramienta RNAold (http://rna.igmors.u-psud.fr/toolbox/arnold/index.php) [Macke et al. 2001].

Se análizaron 44 secuencias de regulación: 22 secuencias de 7 organismos de Firmicutes y 22 secuencias de 15 organismos de Gammaproteobacteria.

Para la búsqueda de secuencias Shine Dalgarno (SD) y secuencias complementarias a la secuencia Shine Dalgarno (anti-SD). Se utilizó la herramienta MEME (http://meme.nbcr.net/meme/tools/meme)  [Bayley et. Al 2009]. 

Se eligio un tamaño de 17nc desde el extremo 3' de la UTR (región de -1 a -17nc) para hacer las búsqueda de la secuencia SD. 
En el grupo de 22 secuencias de Gammaproteobacterias se identificó que la máxima distancia a la que se encuentra la SD es a 10nc del extremo 3' de la UTR (-10) y considerando que la secuencia SD mide 5nc, se asume que la secuencia SD debe estar contenida en un máximo de 15nc desde el extremo 3' de la UTR.  Para estar seguros de que en todas las secuencias sobre las que se va a búscar se incluya a la secuencia SD se han incluido 2nc más en la búsqueda, lo cual da un total de 17nc. Se trato de limitar la búsqueda a secuencias cortas porque secuencias largas favorecen que se obtengan falsos positivos al aumentar el universo de secuencias sobre la que se hace la búsqueda. Se sabe que la secuencia SD tiene restricciones de distancia dadas por el ribosoma que se coloca cercano al primer núcleotido (ATG)

Se observo que si la longitud del motivo se restringe a 5 nucletidos, la búsqueda se vuelve muy estricta y pierde sensibilidad (en el primer motivo solo se incluyen a 12 secuencias). Por lo tanto, se prefirio un motivo más corto (4 nucleótidos) que si fuera compartido entre todas las diferentes secuencias.

Solo 10 de las 22 secuencias análizadas en Gammaproteobacterias presentan una posible secuencia complementarea a la SD (anti-SD), en alv-Alvin_0058 de Allochromatium vinosumesta la secuencia SD esta separada 103 nucleótidos de la secuecncia anti-SD y en el caso de asa-ASA_3905 de Aeromonas  salmonicida 60 nucleótidos, el resto de la las secuencias SD y anti-SD estan separadas por 42 o menos nucleótidos.

Para revisar la complementaridad de estas secuencias se realizó un análisis de estructura secundaria con RNAfold. Se encontraros X casos. 

Caso I la secuencia SD y la secuencia anti-SD coinciden. El modelo de estructura secundaría predicho por RNAfold confirma que la secuencia SD y la anti-SD estan formando pares de bases. En todos los casos la separación entre la región SD y anti-SD es de 40 o menos nucleótidos. Este es el caso de apl-APL_0174 de  Actinobacillus  pleuropneumoniae, asu-Asuc_1506 y asu-Asuc_1129 de Actinobacillus  succinogenes, avn-Avin_44600 de Azotobacter  vinelandii y cja-CJA_2910 de Cellvibrio  japonicus.

Caso II la secuencia SD coincide con una secuencia anti-SD más corta: la estructura secundaría predicha por RNAfold identifica a otra secuencia más corta como la complementarea. Este es el caso de amc-MADE_00146 de Alteromonas  macleodii en el cual se identifico una secuencia complementarea a la SD (CCTT) sin embargo en la estructura secundaría predicha por RNAfold la SD se asocia parcialmente a otra secuencia de 3 nucleótidos más cercana (SD:AAGG antiSD:CCT).

Caso III cuando el apareamiento no es total y alguna de las bases no se aparea: En el modelo de estructura secundaría de RNAfold de la región de regulación de asa-ASA_3415 de Aeromonas salmonicida la región SD se complementa con otra región pero de forma parcial (SD:GAGT con anti-SD:CCA) donde la A de la secuencia SD no se aparea. Y en el caso de aha-AHA_0439 de Aeromonas  hydrophila donde la secuencia SD en vez de aparearse con la secuencia anti-SD identificada se asocia de forma parcial con otra secuencia más cercana (SD:GAGT y anti-SD:ACC), en este caso la A de la secuencia SD no se aparea.

Caso IV cuando la secuencia se aparea por enlaces no canonicos: En el caso de  alv-Alvin_0058 de Allochromatium  vinosum la secuencia SD se reconoce por una secuencia diferente a la secuencia anti-SD predicha utilizando un par de bases no canonico G-T (SD:GGAG anti-SD:CTCT).

Caso V cuando las secuencias SD y anti-SD no se aparean : asa-ASA_3905 de Aeromonas salmonicida presenta una región de regulación muy grande (262nc) en el modelo de estructura secundaría predicho por RNAfold ni la región SD, ni la región anti-SD se aparean entre si, ni con otra secuencia.

En conclución aunque exista una secuencia complementarea a la SD en la región río abajo, no en todos los casos estas secuencias van a estar formando pares de bases. La distancía a la que se encuentre la secuencia complementarea anti-SD de la SD no debe ser mallón a 50 nucleotidos. Pueden darse los casos en que solo 3 nucleótidos se apareen ya sea porque una base de la SD quede desapareada o por que el apareamiento sea solo con 3 nucleótidos continuos.  Todas estas concluciones deben ser revisadas en la bibliografía y en un grupo mallor de secuencias SD y anti-SD para tomarlas como validas y poder considerarlas en próximas búsquedas.

Referencias

Bailey T. L., Boden M., Buske F.A., Frith M., Grant C.E., Clementi L., Ren J., Li W.W. Noble W.S. (2009) MEME SUITE: tools for motif discovery and searching. Nucl. Acids Res. 37:W202-W208. 
Barrick J.E. and Breaker R.R. (2007). The distributions, mechanisms, and structures of metabolite-binding riboswitches. Genome Biol. 8:R239. 
Macke T. et al. (2001) RNAMotif a new RNA secondary structure definition and discovery algorithm. Nucleic Acids Res. 29: 4724–4735.
Zuker,M. (2000) Calculating nucleic acid secondary structure. Curr. Opin. Struct. Biol., 10, 303– 310.