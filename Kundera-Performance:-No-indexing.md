## Apple To Apple comparision:

### Release: 2.0.4

Below mentioned performance numbers generated without indexing support over Kundera (As Pelops & Hector does not provide it explicitly).

**Enviornment:** Amazon AWS ubuntu large instance (ami-09965860).

### Bulk Load:
<table border="1">
<tr>
<td align="center">Number Of Records(Single Thread)</td>
<td align="center">Pelops Time (in ms)</td>
<td align="center">Hector Time (in ms)</td>
<td align="center">Kundera (in ms)</td>
</tr>

<tr>
<td align="right">1</td>
<td align="right">22</td>
<td align="right">56</td>
<td align="right">82</td>
</tr>

<tr>
<td align="right">1000</td>
<td align="right">550</td>
<td align="right">666</td>
<td align="right">925</td>
</tr>

<tr>
<td align="right">4000</td>
<td align="right">1791</td>
<td align="right">1928</td>
<td align="right">2952</td>
</tr>

<tr>
<td align="right">40000</td>
<td align="right">10533</td>
<td align="right">10645</td>
<td align="right">12392</td>
</tr>

<tr>
<td align="right">100000</td>
<td align="right">23832</td>
<td align="right">24675</td>
<td align="right">25994</td>
</tr>

<tr>
<td align="right">1000000</td>
<td align="right">221154</td>
<td align="right">229619</td>
<td align="right">236242</td>
</tr>
</table>


### Concurrent Load:
<table border="1">
<tr>
<td align="center">Number Of Threads (1 record)</td>
<td align="center">Pelops Time (in ms)</td>
<td align="center">Hector Time (in ms)</td>
<td align="center">Kundera (in ms)</td>
</tr>

<tr>
<td align="right">10</td>
<td align="right">53</td>
<td align="right">57</td>
<td align="right">80</td>
</tr>

<tr>
<td align="right">100</td>
<td align="right">232</td>
<td align="right">259</td>
<td align="right">250</td>
</tr>

<tr>
<td align="right">1000</td>
<td align="right">1560</td>
<td align="right">1443</td>
<td align="right">1718</td>
</tr>

<tr>
<td align="right">10000</td>
<td align="right">9120</td>
<td align="right">8514</td>
<td align="right">10127</td>
</tr>

<tr>
<td align="right">40000</td>
<td align="right">28869</td>
<td align="right">28330</td>
<td align="right">29506</td>
</tr>

<tr>
<td align="right">50000</td>
<td align="right">36454</td>
<td align="right">34823</td>
<td align="right">36336</td>
</tr>

<tr>
<td align="right">100000</td>
<td align="right">68586</td>
<td align="right">65513</td>
<td align="right">69513</td>
</tr>
</table>

### Concurrent Load + Bulk Load:
<table border="1">
<tr>
<td align="center">Number Of Threads (1000 rec/ thread)</td>
<td align="center">Pelops Time (in ms)</td>
<td align="center">Hector Time (in ms)</td>
<td align="center">Kundera (in ms)</td>
</tr>

<tr>
<td align="right">10</td>
<td align="right">3968</td>
<td align="right">4434</td>
<td align="right">5085</td>
</tr>

<tr>
<td align="right">100</td>
<td align="right">21560</td>
<td align="right">22329</td>
<td align="right">25274</td>
</tr>

<tr>
<td align="right">1000</td>
<td align="right">227232</td>
<td align="right">207834</td>
<td align="right">226541</td>
</tr>
</table>

**Source Code:** Source code for producing these results is available [here](https://github.com/downloads/impetus-opensource/Kundera/Perf_I131211_cwi.jar).

**Steps to run:**

1. Download jar.
2. java -jar <PATH to jar> {Number of records} {client type} {process mode} { number of threads} -Xmx1024m -XX:MaxPermSize=128m (e.g. java -jar /home/impadmin/workspace/Perf_I81211_c.jar 1  pelops b -Xmx1024m -XX:MaxPermSize=128m

 {client type} => 1) Pelops 2) kundera 3) Hector
 {process mode} => 1)c(Cnoncurrent) 2) b(Bulk) 3)cb(Concurrent+Bulk)


## Disclaimer:
Above mentioned results are on the specified environment and use case and might have different outcome in other cases