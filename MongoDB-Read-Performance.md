Recently we did performance test over current kundera release. This release enable us to fully utilize usage of secondary index support provided by cassandra. So here are details (given below) :

 * Enviornment: CentOS 6.2.

### Bulk Load:
<table border="1">
<tr>
<td align="left" rowspan="3">Number Of Records(Single Thread)</td>
<td align="center" colspan="4">Kundera Time (in ms)</td>
<td align="center" colspan="4">Native Time (in ms)</td>
<td align="right" colspan="4">Spring Data (in ms)</td>
</tr>

<tr>
<td align="center" colspan="2">Find by id</td>
<td align="center" colspan="2">Find by column</td>
<td align="center" colspan="2">Find by id</td>
<td align="center" colspan="2">Find by column</td>
<td align="center" colspan="2">Find by id</td>
<td align="center" colspan="2">Find by column</td>
</tr>

<tr>
<td align="center">Find one</td>
<td align="center">Find all</td>
<td align="center">Find one</td>
<td align="center">Find all</td>
<td align="center">Find one</td>
<td align="center">Find all</td>
<td align="center">Find one</td>
<td align="center">Find all</td>
<td align="center">Find one</td>
<td align="center">Find all</td>
<td align="center">Find one</td>
<td align="center">Find all</td>
</tr>


<tr>
<td align="right">1</td>
<td align="right">7</td>
<td align="right">6</td>
<td align="right">28</td>
<td align="right">1</td>
<td align="right">1</td>
<td align="right">1</td>
<td align="right">1</td>
<td align="right">1</td>
<td align="right">13</td>
<td align="right">816</td>
<td align="right">1</td>
<td align="right">1</td>
</tr>

<tr>
<td align="right">1000</td>
<td align="right">175</td>
<td align="right">19</td>
<td align="right">307</td>
<td align="right">6</td>
<td align="right">129</td>
<td align="right">10</td>
<td align="right">182</td>
<td align="right">4</td>
<td align="right">294</td>
<td align="right">84</td>
<td align="right">337</td>
<td align="right">69</td>
</tr>

<tr>
<td align="right">4000</td>
<td align="right">668</td>
<td align="right">26</td>
<td align="right">1157</td>
<td align="right">22</td>
<td align="right">479</td>
<td align="right">28</td>
<td align="right">769</td>
<td align="right">19</td>
<td align="right">1225</td>
<td align="right">280</td>
<td align="right">1406</td>
<td align="right">234</td>
</tr>

<tr>
<td align="right">40000</td>
<td align="right">4666</td>
<td align="right">203</td>
<td align="right">8553</td>
<td align="right">272</td>
<td align="right">3587</td>
<td align="right">102</td>
<td align="right">7401</td>
<td align="right">117</td>
<td align="right">9081</td>
<td align="right">2347</td>
<td align="right">12220</td>
<td align="right">2324</td>
</tr>

<tr>
<td align="right">100000</td>
<td align="right">12462</td>
<td align="right">531</td>
<td align="right">20192</td>
<td align="right">562</td>
<td align="right">7621</td>
<td align="right">423</td>
<td align="right">18388</td>
<td align="right">481</td>
<td align="right">22666</td>
<td align="right">5865</td>
<td align="right">30644</td>
<td align="right">5809</td>
</tr>

<tr>
<td align="right">1000000</td>
<td align="right">152008</td>
<td align="right">5125</td>
<td align="right">222279</td>
<td align="right">14616</td>
<td align="right">91884</td>
<td align="right">2993</td>
<td align="right">182554</td>
<td align="right">3118</td>
<td align="right">211928</td>
<td align="right">58964</td>
<td align="right">297433</td>
<td align="right">59263</td>
</tr>
</table>


### Concurrent Load:
<table border="1">
<tr>
<td align="center" rowspan="3">Number Of Threads (1 record)</td>
<td align="center" colspan="4">Kundera Time (in ms)</td>
<td align="center" colspan="4">Native Time (in ms)</td>
<td align="right" colspan="4">Spring Data (in ms)</td>
</tr>

<tr>
<td align="center" colspan="2">Find by id</td>
<td align="center" colspan="2">Find by column</td>
<td align="center" colspan="2">Find by id</td>
<td align="center" colspan="2">Find by column</td>
<td align="center" colspan="2">Find by id</td>
<td align="center" colspan="2">Find by column</td>
</tr>

<tr>
<td align="center">Find one</td>
<td align="center">Find all</td>
<td align="center">Find one</td>
<td align="center">Find all</td>
<td align="center">Find one</td>
<td align="center">Find all</td>
<td align="center">Find one</td>
<td align="center">Find all</td>
<td align="center">Find one</td>
<td align="center">Find all</td>
<td align="center">Find one</td>
<td align="center">Find all</td>
</tr>

<tr>
<td align="right">10</td>
<td align="right">26</td>
<td align="right">1</td>
<td align="right">1</td>
<td align="right">1</td>
<td align="right">636</td>
<td align="right">1</td>
<td align="right">124</td>
<td align="right">1</td>
<td align="right">704</td>
<td align="right">1</td>
<td align="right">1</td>
<td align="right">1</td>
</tr>

<tr>
<td align="right">100</td>
<td align="right">1917</td>
<td align="right">1</td>
<td align="right">1</td>
<td align="right">1</td>
<td align="right">2380</td>
<td align="right">1</td>
<td align="right">1</td>
<td align="right">1</td>
<td align="right">1762</td>
<td align="right">1</td>
<td align="right">1</td>
<td align="right">1</td>
</tr>

<tr>
<td align="right">1000</td>
<td align="right">3709</td>
<td align="right">2</td>
<td align="right">1</td>
<td align="right">1</td>
<td align="right">4644</td>
<td align="right">1</td>
<td align="right">3</td>
<td align="right">5</td>
<td align="right">3269</td>
<td align="right">3</td>
<td align="right">1</td>
<td align="right">1</td>
</tr>

<tr>
<td align="right">10000</td>
<td align="right">2285</td>
<td align="right">12</td>
<td align="right">10</td>
<td align="right">16</td>
<td align="right">2292</td>
<td align="right">15</td>
<td align="right">16</td>
<td align="right">22</td>
<td align="right">2789</td>
<td align="right">18</td>
<td align="right">25</td>
<td align="right">7</td>
</tr>

<tr>
<td align="right">40000</td>
<td align="right">7215</td>
<td align="right">59</td>
<td align="right">71</td>
<td align="right">53</td>
<td align="right">5030</td>
<td align="right">51</td>
<td align="right">80</td>
<td align="right">58</td>
<td align="right">10485</td>
<td align="right">54</td>
<td align="right">46</td>
<td align="right">61</td>
</tr>

<tr>
<td align="right">50000</td>
<td align="right">9056</td>
<td align="right">78</td>
<td align="right">76</td>
<td align="right">61</td>
<td align="right">6400</td>
<td align="right">68</td>
<td align="right">75</td>
<td align="right">46</td>
<td align="right">13306</td>
<td align="right">55</td>
<td align="right">87</td>
<td align="right">74</td>
</tr>

<tr>
<td align="right">100000</td>
<td align="right">17795</td>
<td align="right">152</td>
<td align="right">176</td>
<td align="right">117</td>
<td align="right">12265</td>
<td align="right">122</td>
<td align="right">163</td>
<td align="right">156</td>
<td align="right">26353</td>
<td align="right">133</td>
<td align="right">173</td>
<td align="right">142</td>
</tr>
</table>

### Concurrent Load + Bulk Load:
<table border="1">
<tr>
<td align="center" rowspan="3">Number Of Threads (1000 rec/ thread)</td>
<td align="center" colspan="4">Kundera Time (in ms)</td>
<td align="center" colspan="4">Native Time (in ms)</td>
<td align="right" colspan="4">Spring Data (in ms)</td>
</tr>

<tr>
<td align="center" colspan="2">Find by id</td>
<td align="center" colspan="2">Find by column</td>
<td align="center" colspan="2">Find by id</td>
<td align="center" colspan="2">Find by column</td>
<td align="center" colspan="2">Find by id</td>
<td align="center" colspan="2">Find by column</td>
</tr>

<tr>
<td align="center">Find one</td>
<td align="center">Find all</td>
<td align="center">Find one</td>
<td align="center">Find all</td>
<td align="center">Find one</td>
<td align="center">Find all</td>
<td align="center">Find one</td>
<td align="center">Find all</td>
<td align="center">Find one</td>
<td align="center">Find all</td>
<td align="center">Find one</td>
<td align="center">Find all</td>
</tr>

<tr>
<td align="right">10</td>
<td align="right">1404</td>
<td align="right">1</td>
<td align="right">1</td>
<td align="right">1</td>
<td align="right">2207</td>
<td align="right">1</td>
<td align="right">1</td>
<td align="right">1</td>
<td align="right">2542</td>
<td align="right">1</td>
<td align="right">1</td>
<td align="right">1</td>
</tr>

<tr>
<td align="right">100</td>
<td align="right">14612</td>
<td align="right">1</td>
<td align="right">1</td>
<td align="right">1</td>
<td align="right">11664</td>
<td align="right">1</td>
<td align="right">1</td>
<td align="right">1</td>
<td align="right">25443</td>
<td align="right">1</td>
<td align="right">1</td>
<td align="right">1</td>
</tr>

<tr>
<td align="right">1000</td>
<td align="right">145748</td>
<td align="right">2</td>
<td align="right">3</td>
<td align="right">3</td>
<td align="right">20255</td>
<td align="right">1</td>
<td align="right">1</td>
<td align="right">1</td>
<td align="right">42229</td>
<td align="right">1</td>
<td align="right">1</td>
<td align="right">3</td>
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