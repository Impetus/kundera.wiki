Recently we did performance test over current kundera release. This release enable us to fully utilize usage of secondary index support provided by cassandra. So here are details (given below) :

 * Enviornment: CentOS 6.2.

### Bulk Load:
<table border="1">
<tr>
<td align="center">Number Of Records(Single Thread)</td>
<td>
<tr align="center">Pelops Time (in ms)</tr>
<tr>
<td align="center">Find by id</td>
<td align="center">Find by column</td>
</tr>
<tr>
<td align="center">Find one</td>
<td align="center">Find all</td>
<td align="center">Find one</td>
<td align="center">Find all</td>
</tr>
</td>
<td align="center">Hector Time (in ms)</td>
<td align="center">Kundera (in ms)</td>
</tr>

<tr>
<td align="right">1</td>
<td align="right">3</td>
<td align="right">15</td>
<td align="right">66</td>
</tr>

<tr>
<td align="right">1000</td>
<td align="right">167</td>
<td align="right">211</td>
<td align="right">1122</td>
</tr>

<tr>
<td align="right">4000</td>
<td align="right">709</td>
<td align="right">931</td>
<td align="right">2422</td>
</tr>

<tr>
<td align="right">40000</td>
<td align="right">6435</td>
<td align="right">6429</td>
<td align="right">8416</td>
</tr>

<tr>
<td align="right">100000</td>
<td align="right">14383</td>
<td align="right">16417</td>
<td align="right">19843</td>
</tr>

<tr>
<td align="right">1000000</td>
<td align="right">163779</td>
<td align="right">162660</td>
<td align="right">185139</td>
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
<td align="right">8</td>
<td align="right">13</td>
<td align="right">24</td>
</tr>

<tr>
<td align="right">100</td>
<td align="right">54</td>
<td align="right">71</td>
<td align="right">244</td>
</tr>

<tr>
<td align="right">1000</td>
<td align="right">507</td>
<td align="right">553</td>
<td align="right">1433</td>
</tr>

<tr>
<td align="right">10000</td>
<td align="right">4449</td>
<td align="right">4622</td>
<td align="right">6198</td>
</tr>

<tr>
<td align="right">40000</td>
<td align="right">17129</td>
<td align="right">15977</td>
<td align="right">19852</td>
</tr>

<tr>
<td align="right">50000</td>
<td align="right">21835</td>
<td align="right">21597</td>
<td align="right">24969</td>
</tr>

<tr>
<td align="right">100000</td>
<td align="right">43643</td>
<td align="right">45286</td>
<td align="right">51869</td>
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
<td align="right">1813</td>
<td align="right">2030</td>
<td align="right">3304</td>
</tr>

<tr>
<td align="right">100</td>
<td align="right">15469</td>
<td align="right">17400</td>
<td align="right">20478</td>
</tr>

<tr>
<td align="right">1000</td>
<td align="right">168812</td>
<td align="right">164529</td>
<td align="right">196495</td>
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

[[HOME]