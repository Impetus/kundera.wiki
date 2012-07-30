Recently we did performance test over current kundera release(Kundera-2.0.7). This release enable us to fully utilize usage of secondary index support provided by cassandra. So here are details (given below) :

### Release: 2.0.7
 * Enviornment: Amazon AWS ubuntu large instance (ami-09965860).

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
<td align="right">108</td>
<td align="right">123</td>
<td align="right">173</td>
</tr>

<tr>
<td align="right">1000</td>
<td align="right">1882</td>
<td align="right">1775</td>
<td align="right">2016</td>
</tr>

<tr>
<td align="right">4000</td>
<td align="right">5005</td>
<td align="right">4086</td>
<td align="right">5128</td>
</tr>

<tr>
<td align="right">40000</td>
<td align="right">17882</td>
<td align="right">16718</td>
<td align="right">18903</td>
</tr>

<tr>
<td align="right">100000</td>
<td align="right">38940</td>
<td align="right">36776</td>
<td align="right">41497</td>
</tr>

<tr>
<td align="right">1000000</td>
<td align="right">422926</td>
<td align="right">416727</td>
<td align="right">451988</td>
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
<td align="right">148</td>
<td align="right">100</td>
<td align="right">117</td>
</tr>

<tr>
<td align="right">100</td>
<td align="right">350</td>
<td align="right">363</td>
<td align="right">361</td>
</tr>

<tr>
<td align="right">1000</td>
<td align="right">1793</td>
<td align="right">1885</td>
<td align="right">2180</td>
</tr>

<tr>
<td align="right">10000</td>
<td align="right">11478</td>
<td align="right">11480</td>
<td align="right">14262</td>
</tr>

<tr>
<td align="right">40000</td>
<td align="right">38887</td>
<td align="right">37241</td>
<td align="right">41977</td>
</tr>

<tr>
<td align="right">50000</td>
<td align="right">48646</td>
<td align="right">47749</td>
<td align="right">49285</td>
</tr>

<tr>
<td align="right">100000</td>
<td align="right">91280</td>
<td align="right">92874</td>
<td align="right">97707</td>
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
<td align="right">5929</td>
<td align="right">5286</td>
<td align="right">7722</td>
</tr>

<tr>
<td align="right">100</td>
<td align="right">34750</td>
<td align="right">32228</td>
<td align="right">39124</td>
</tr>

<tr>
<td align="right">1000</td>
<td align="right">368022</td>
<td align="right">352711</td>
<td align="right">393931</td>
</tr>
</table>


**Source Code:** Source code for producing these results is available [here](https://github.com/downloads/impetus-opensource/Kundera/kundera-cassandra-2.0.7-perf.jar).

**Steps to run:**

1. Download jar.
2. java -jar <PATH to jar> {Number of records} {client type} {process mode} { number of threads} -Xmx1024m -XX:MaxPermSize=128m (e.g. java -jar /home/impadmin/workspace/kundera-cassandra-2.0.7-perf.jar 1  pelops b -Xmx1024m -XX:MaxPermSize=128m

 {client type} => 1) Pelops 2) kundera 3) Hector
 {process mode} => 1)c(Cnoncurrent) 2) b(Bulk) 3)cb(Concurrent+Bulk)

## Disclaimer:
Above mentioned results are on the specified environment and use case and might have different outcome in other cases