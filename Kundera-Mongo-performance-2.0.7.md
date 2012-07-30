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
<td align="right">1</td>
<td align="right">5</td>
<td align="right">119</td>
<td align="right">37</td>
</tr>

<tr>
<td align="right">1000</td>
<td align="right">54</td>
<td align="right">143</td>
<td align="right">645</td>
<td align="right">244</td>
</tr>

<tr>
<td align="right">4000</td>
<td align="right">97</td>
<td align="right">300</td>
<td align="right">1693</td>
<td align="right">534</td>
</tr>

<tr>
<td align="right">40000</td>
<td align="right">485</td>
<td align="right">1254</td>
<td align="right">12464</td>
<td align="right">1664</td>
</tr>

<tr>
<td align="right">100000</td>
<td align="right">1476</td>
<td align="right">2125</td>
<td align="right">30880</td>
<td align="right">2179</td>
</tr>

<tr>
<td align="right">1000000</td>
<td align="right">13561</td>
<td align="right">18642</td>
<td align="right">311743</td>
<td align="right">24020</td>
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
<td align="right">7</td>
<td align="right">11</td>
<td align="right">122</td>
<td align="right">12</td>
</tr>

<tr>
<td align="right">100</td>
<td align="right">23</td>
<td align="right">46</td>
<td align="right">130</td>
<td align="right">72</td>
</tr>

<tr>
<td align="right">1000</td>
<td align="right">178</td>
<td align="right">364</td>
<td align="right">560</td>
<td align="right">500</td>
</tr>

<tr>
<td align="right">10000</td>
<td align="right">1442</td>
<td align="right">2282</td>
<td align="right">3271</td>
<td align="right">2814</td>
</tr>

<tr>
<td align="right">40000</td>
<td align="right">5734</td>
<td align="right">7443</td>
<td align="right">10314</td>
<td align="right">7053</td>
</tr>

<tr>
<td align="right">50000</td>
<td align="right">7055</td>
<td align="right">8470</td>
<td align="right">12667</td>
<td align="right">8673</td>
</tr>

<tr>
<td align="right">100000</td>
<td align="right">14167</td>
<td align="right">16917</td>
<td align="right">24668</td>
<td align="right">17414</td>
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
<td align="right">223</td>
<td align="right">740</td>
<td align="right">2886</td>
<td align="right">1272</td>
</tr>

<tr>
<td align="right">100</td>
<td align="right">1448</td>
<td align="right">1961</td>
<td align="right">14542</td>
<td align="right">2874</td>
</tr>

<tr>
<td align="right">1000</td>
<td align="right">12627</td>
<td align="right">23617</td>
<td align="right">308164</td>
<td align="right">27199</td>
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