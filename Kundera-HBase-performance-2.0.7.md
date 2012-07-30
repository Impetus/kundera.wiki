Recently we did performance test over current kundera release(Kundera-2.0.7). This release enable us to fully utilize usage of filter/filterList support provided by hbase. So here are details (given below) :

### Release: 2.0.7
 * Enviornment: Amazon AWS ubuntu large instance (ami-09965860).

### Bulk Load:
<table border="1">
<tr>
<td align="center">Number Of Records(Single Thread)</td>
<td align="center">Kundera (in ms)</td>
<td align="center">Native Time (in ms)</td>
<td align="center">Datanucleus Time (in ms)</td>
</tr>

<tr>
<td align="right">1</td>
<td align="right">154</td>
<td align="right">11</td>
<td align="right">165</td>
</tr>

<tr>
<td align="right">1000</td>
<td align="right">2175</td>
<td align="right">439</td>
<td align="right">2133</td>
</tr>

<tr>
<td align="right">4000</td>
<td align="right">6396</td>
<td align="right">1765</td>
<td align="right">7636</td>
</tr>

<tr>
<td align="right">40000</td>
<td align="right">23572</td>
<td align="right">15262</td>
<td align="right">81313</td>
</tr>

<tr>
<td align="right">100000</td>
<td align="right">44817</td>
<td align="right">36750</td>
<td align="right">224690</td>
</tr>

<tr>
<td align="right">1000000</td>
<td align="right">441918</td>
<td align="right">375377</td>
<td align="right">Not present</td>
</tr>
</table>


### Concurrent Load:
<table border="1">
<tr>
<td align="center">Number Of Threads (1 record)</td>
<td align="center">Kundera (in ms)</td>
<td align="center">Native Time (in ms)</td>
<td align="center">Datanucleus Time (in ms)</td>
</tr>

<tr>
<td align="right">10</td>
<td align="right">46</td>
<td align="right">18</td>
<td align="right">179</td>
</tr>

<tr>
<td align="right">100</td>
<td align="right">288</td>
<td align="right">112</td>
<td align="right">463</td>
</tr>

<tr>
<td align="right">1000</td>
<td align="right">2501</td>
<td align="right">879</td>
<td align="right">2525</td>
</tr>

<tr>
<td align="right">10000</td>
<td align="right">17566</td>
<td align="right">7991</td>
<td align="right">14899</td>
</tr>

<tr>
<td align="right">40000</td>
<td align="right">37745</td>
<td align="right">27825</td>
<td align="right">44823</td>
</tr>

<tr>
<td align="right">50000</td>
<td align="right">46446</td>
<td align="right">33757</td>
<td align="right">55026</td>
</tr>

<tr>
<td align="right">100000</td>
<td align="right">91013</td>
<td align="right">66903</td>
<td align="right">106193</td>
</tr>
</table>

### Concurrent Load + Bulk Load:
<table border="1">
<tr>
<td align="center">Number Of Threads (1000 rec/ thread)</td>
<td align="center">Kundera (in ms)</td>
<td align="center">Native Time (in ms)</td>
<td align="center">Datanucleus Time (in ms)</td>
</tr>

<tr>
<td align="right">10</td>
<td align="right">14357</td>
<td align="right">4007</td>
<td align="right">13001</td>
</tr>

<tr>
<td align="right">100</td>
<td align="right">48640</td>
<td align="right">37300</td>
<td align="right">89744</td>
</tr>

<tr>
<td align="right">1000</td>
<td align="right">478872</td>
<td align="right">365430</td>
<td align="right">1044850</td>
</tr>
</table>


**Source Code:** Source code for producing these results is available here 

1. [For kundera and native hbase](https://github.com/downloads/impetus-opensource/Kundera/kundera-hbase-2.0.7-perf.jar)
2. [For datanucleus hbase](https://github.com/downloads/impetus-opensource/Kundera/datanucleus-performance.zip).

**Steps to run kundera & native hbase jar:**

1. Download jar.
2. java -jar <PATH to jar> -Xmx1024m -XX:MaxPermSize=128m (e.g. java -jar /home/impadmin/workspace/kundera-hbase-2.0.7-perf.jar -Xmx1024m -XX:MaxPermSize=128m

**Steps to run datanucleus performance jar:**
  
1. Download datanucleus-performance.zip.
2. Extract zip.
3. java -jar <PATH to jar> {Number of records} {client type} {process mode} { number of threads} -Xmx1024m -XX:MaxPermSize=128m (e.g. java -jar /home/impadmin/workspace/datanucleus-hbase-perf.jar 1 dataNucleus b -Xmx1024m -XX:MaxPermSize=128m

 {client type} => datanucleus
 {process mode} => 1)c(Cnoncurrent) 2) b(Bulk) 3)cb(Concurrent+Bulk)

## Disclaimer:
Above mentioned results are on the specified environment and use case and might have different outcome in other cases