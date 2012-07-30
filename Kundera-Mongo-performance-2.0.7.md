Recently we did performance test(over mongoDB) over current kundera release(Kundera-2.0.7). So here are details (given below) :

### Release: 2.0.7
 * Enviornment: Amazon AWS ubuntu large instance (ami-09965860).

### Bulk Load:
<table border="1">
<tr>
<td align="center">Number Of Records(Single Thread)</td>
<td align="center">Native API Time (in ms)</td>
<td align="center">SpringData Time (in ms)</td>
<td align="center">Morphia (in ms)</td>
<td align="center">Kundera (in ms)</td>
</tr>

<tr>
<td align="right">1</td>
<td align="right">27</td>
<td align="right">9</td>
<td align="right">31</td>
<td align="right">36</td>
</tr>

<tr>
<td align="right">1000</td>
<td align="right">271</td>
<td align="right">527</td>
<td align="right">628</td>
<td align="right">439</td>
</tr>

<tr>
<td align="right">4000</td>
<td align="right">783</td>
<td align="right">1511</td>
<td align="right">2061</td>
<td align="right">1341</td>
</tr>

<tr>
<td align="right">40000</td>
<td align="right">2579</td>
<td align="right">3882</td>
<td align="right">9623</td>
<td align="right">4626</td>
</tr>

<tr>
<td align="right">100000</td>
<td align="right">4051</td>
<td align="right">6452</td>
<td align="right">18089</td>
<td align="right">6455</td>
</tr>

<tr>
<td align="right">1000000</td>
<td align="right">33864</td>
<td align="right">38169</td>
<td align="right">161793</td>
<td align="right">37438</td>
</tr>
</table>


### Concurrent Load:
<table border="1">
<tr>
<td align="center">Number Of Threads (1 record)</td>
<td align="center">Native API Time (in ms)</td>
<td align="center">SpringData Time (in ms)</td>
<td align="center">Morphia (in ms)</td>
<td align="center">Kundera (in ms)</td>
</tr>

<tr>
<td align="right">10</td>
<td align="right">37</td>
<td align="right">20</td>
<td align="right">50</td>
<td align="right">45</td>
</tr>

<tr>
<td align="right">100</td>
<td align="right">109</td>
<td align="right">118</td>
<td align="right">138</td>
<td align="right">118</td>
</tr>

<tr>
<td align="right">1000</td>
<td align="right">501</td>
<td align="right">829</td>
<td align="right">1082</td>
<td align="right">676</td>
</tr>

<tr>
<td align="right">10000</td>
<td align="right">4099</td>
<td align="right">4859</td>
<td align="right">6583</td>
<td align="right">5065</td>
</tr>

<tr>
<td align="right">40000</td>
<td align="right">11572</td>
<td align="right">13268</td>
<td align="right">16373</td>
<td align="right">13559</td>
</tr>

<tr>
<td align="right">50000</td>
<td align="right">13604</td>
<td align="right">15844</td>
<td align="right">19822</td>
<td align="right">16238</td>
</tr>

<tr>
<td align="right">100000</td>
<td align="right">24755</td>
<td align="right">28932</td>
<td align="right">35576</td>
<td align="right">29129</td>
</tr>
</table>

### Concurrent Load + Bulk Load:
<table border="1">
<tr>
<td align="center">Number Of Threads (1000 rec/ thread)</td>
<td align="center">Native API Time (in ms)</td>
<td align="center">SpringData Time (in ms)</td>
<td align="center">Morphia (in ms)</td>
<td align="center">Kundera (in ms)</td>
</tr>

<tr>
<td align="right">10</td>
<td align="right">1117</td>
<td align="right">2195</td>
<td align="right">3677</td>
<td align="right">2093</td>
</tr>

<tr>
<td align="right">100</td>
<td align="right">3706</td>
<td align="right">6002</td>
<td align="right">19177</td>
<td align="right">6970</td>
</tr>

<tr>
<td align="right">1000</td>
<td align="right">28401</td>
<td align="right">31415</td>
<td align="right">156349</td>
<td align="right">41367</td>
</tr>
</table>


**Source Code:** Source code for producing these results is available [here](https://github.com/downloads/impetus-opensource/Kundera/kundera-2.0.7-perf.jar).

**Steps to run:**

1. Download jar.
2. java -jar <PATH to jar> {Number of records} {client type} {process mode} { number of threads} -Xmx1024m -XX:MaxPermSize=128m (e.g. java -jar /home/impadmin/workspace/kundera-2.0.7-perf.jar 1  pelops b -Xmx1024m -XX:MaxPermSize=128m

 {client type} => 1) kunderaMongo 2) springData 3) NativeMongoAPI 4) morphia
 {process mode} => 1)c(Cnoncurrent) 2) b(Bulk) 3)cb(Concurrent+Bulk)

## Disclaimer:
Above mentioned results are on the specified environment and use case and might have different outcome in other cases