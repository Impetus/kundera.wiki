Recently we did performance test over current kundera release. This release enable us to fully utilize usage of secondary index support provided by cassandra. So here are details (given below) :

 * Enviornment: CentOS 6.2.

### Bulk Load:
<table border="1">
<tr>
<td align="left" rowspan="3">Number Of Records(Single Thread)</td>
<td align="center" colspan="4">Pelops Time (in ms)</td>
<td align="center" colspan="4">Hector Time (in ms)</td>
<td align="right" colspan="4">Kundera (in ms)</td>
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
<td align="right">36</td>
<td align="right">33</td>
<td align="right">55</td>
<td align="right">3</td>
<td align="right">75</td>
<td align="right">7</td>
<td align="right">78</td>
<td align="right">5</td>
<td align="right">50</td>
<td align="right">25</td>
<td align="right">54</td>
<td align="right">4</td>
</tr>

<tr>
<td align="right">1000</td>
<td align="right">1349</td>
<td align="right">137</td>
<td align="right">1211</td>
<td align="right">136</td>
<td align="right">3145</td>
<td align="right">104</td>
<td align="right">10452</td>
<td align="right">86</td>
<td align="right">1888</td>
<td align="right">119</td>
<td align="right">2574</td>
<td align="right">480</td>
</tr>

<tr>
<td align="right">4000</td>
<td align="right">2651</td>
<td align="right">322</td>
<td align="right">2318</td>
<td align="right">179</td>
<td align="right">8285</td>
<td align="right">289</td>
<td align="right">113159</td>
<td align="right">76</td>
<td align="right">5760</td>
<td align="right">238</td>
<td align="right">7975</td>
<td align="right">1227</td>
</tr>

<tr>
<td align="right">40000</td>
<td align="right">36418</td>
<td align="right">682</td>
<td align="right">42507</td>
<td align="right">11783</td>
<td align="right">57158</td>
<td align="right">1017</td>
<td align="right">NA</td>
<td align="right">NA</td>
<td align="right">35029</td>
<td align="right">895</td>
<td align="right">65410</td>
<td align="right">11366</td>
</tr>

<tr>
<td align="right">100000</td>
<td align="right">78145</td>
<td align="right">7313</td>
<td align="right">129994</td>
<td align="right">28868</td>
<td align="right">248391</td>
<td align="right">2184</td>
<td align="right">NA</td>
<td align="right">NA</td>
<td align="right">83475</td>
<td align="right">1800</td>
<td align="right">134674</td>
<td align="right">28392</td>
</tr>

<tr>
<td align="right">1000000</td>
<td align="right">NA</td>
<td align="right">NA</td>
<td align="right">NA</td>
<td align="right">NA</td>
<td align="right">NA</td>
<td align="right">NA</td>
<td align="right">NA</td>
<td align="right">NA</td>
<td align="right">NA</td>
<td align="right">NA</td>
<td align="right">NA</td>
<td align="right">NA</td>
</tr>
</table>


### Concurrent Load:
<table border="1">
<tr>
<td align="center" rowspan="3">Number Of Threads (1 record)</td>
<td align="center" colspan="4">Pelops Time (in ms)</td>
<td align="center" colspan="4">Hector Time (in ms)</td>
<td align="right" colspan="4">Kundera (in ms)</td>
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
<td align="right">58</td>
<td align="right">57</td>
<td align="right">571</td>
<td align="right">NA</td>
<td align="right">136</td>
<td align="right">38</td>
<td align="right">125</td>
<td align="right">NA</td>
<td align="right">64</td>
<td align="right">44</td>
<td align="right">78</td>
<td align="right">NA</td>
</tr>

<tr>
<td align="right">100</td>
<td align="right">217</td>
<td align="right">189</td>
<td align="right">2867</td>
<td align="right">NA</td>
<td align="right">1076</td>
<td align="right">261</td>
<td align="right">469</td>
<td align="right">NA</td>
<td align="right">143</td>
<td align="right">152</td>
<td align="right">278</td>
<td align="right">NA</td>
</tr>

<tr>
<td align="right">1000</td>
<td align="right">1141</td>
<td align="right">1042</td>
<td align="right">7687</td>
<td align="right">NA</td>
<td align="right">3050</td>
<td align="right">1715</td>
<td align="right">4025</td>
<td align="right">NA</td>
<td align="right">691</td>
<td align="right">830</td>
<td align="right">3094</td>
<td align="right">NA</td>
</tr>

<tr>
<td align="right">10000</td>
<td align="right">4543</td>
<td align="right">3999</td>
<td align="right">23042</td>
<td align="right">NA</td>
<td align="right">18335</td>
<td align="right">10483</td>
<td align="right">26393</td>
<td align="right">NA</td>
<td align="right">3894</td>
<td align="right">224277</td>
<td align="right">20352</td>
<td align="right">NA</td>
</tr>

<tr>
<td align="right">40000</td>
<td align="right">13061</td>
<td align="right">10182</td>
<td align="right">80789</td>
<td align="right">NA</td>
<td align="right">NA</td>
<td align="right">NA</td>
<td align="right">NA</td>
<td align="right">NA</td>
<td align="right">16347</td>
<td align="right">1126699</td>
<td align="right">80489</td>
<td align="right">NA</td>
</tr>

<tr>
<td align="right">50000</td>
<td align="right">56346</td>
<td align="right">76955</td>
<td align="right">100712</td>
<td align="right">NA</td>
<td align="right">NA</td>
<td align="right">NA</td>
<td align="right">NA</td>
<td align="right">NA</td>
<td align="right">24700</td>
<td align="right">1257103</td>
<td align="right">99273</td>
<td align="right">NA</td>
</tr>

<tr>
<td align="right">100000</td>
<td align="right">110118</td>
<td align="right">149991</td>
<td align="right">199755</td>
<td align="right">NA</td>
<td align="right">NA</td>
<td align="right">NA</td>
<td align="right">NA</td>
<td align="right">NA</td>
<td align="right">NA</td>
<td align="right">NA</td>
<td align="right">17421</td>
<td align="right">NA</td>
</tr>
</table>

### Concurrent Load + Bulk Load:
<table border="1">
<tr>
<td align="center" rowspan="3">Number Of Threads (1000 rec/ thread)</td>
<td align="center" colspan="4">Pelops Time (in ms)</td>
<td align="center" colspan="4">Hector Time (in ms)</td>
<td align="right" colspan="4">Kundera (in ms)</td>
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
<td align="right">404</td>
<td align="right">282</td>
<td align="right">7449</td>
<td align="right">1149</td>
<td align="right">18970</td>
<td align="right">340</td>
<td align="right">71283</td>
<td align="right">NA</td>
<td align="right">10616</td>
<td align="right">506</td>
<td align="right">16735</td>
<td align="right">NA</td>
</tr>

<tr>
<td align="right">100</td>
<td align="right">24837</td>
<td align="right">1988</td>
<td align="right">3026649</td>
<td align="right">42114</td>
<td align="right">234931</td>
<td align="right">2382</td>
<td align="right">NA</td>
<td align="right">NA</td>
<td align="right">78209</td>
<td align="right">2332</td>
<td align="right">257876</td>
<td align="right">NA</td>
</tr>

<tr>
<td align="right">1000</td>
<td align="right"></td>
<td align="right"></td>
<td align="right"></td>
<td align="right"></td>
<td align="right"></td>
<td align="right"></td>
<td align="right"></td>
<td align="right"></td>
<td align="right"></td>
<td align="right"></td>
<td align="right"></td>
<td align="right"></td>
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

[[HOME]]