## Release: 2.0.4

## Apple to Apple comparision?  
*As Pelops and Hector does not provide indexing support. So we did an attempt to compare results b/w Pelops, Hector and Kundera without index support. Result are published on this [link](https://github.com/impetus-opensource/Kundera/wiki/Kundera-Performance:-No-indexing)

## Given below results are for Kundera 2.0.4 release with index support.

Recent release of Kundera 2.0.4 has gone through lots of performance improvement and major refactoring. We had an attempt on comparing Kundera's performance(****with index support) with other cassandra clients(e.g. Pelops and Hector).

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
<td align="right">25</td>
<td align="right">40</td>
<td align="right">93</td>
</tr>

<tr>
<td align="right">1000</td>
<td align="right">677</td>
<td align="right">957</td>
<td align="right">1719</td>
</tr>

<tr>
<td align="right">4000</td>
<td align="right">2131</td>
<td align="right">2429</td>
<td align="right">3901</td>
</tr>

<tr>
<td align="right">40000</td>
<td align="right">13009</td>
<td align="right">13075</td>
<td align="right">22158</td>
</tr>

<tr>
<td align="right">100000</td>
<td align="right">28884</td>
<td align="right">30097</td>
<td align="right">44876</td>
</tr>

<tr>
<td align="right">1000000</td>
<td align="right">256986</td>
<td align="right">262067</td>
<td align="right">375137</td>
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
<td align="right">56</td>
<td align="right">118</td>
</tr>

<tr>
<td align="right">100</td>
<td align="right">232</td>
<td align="right">281</td>
<td align="right">552</td>
</tr>

<tr>
<td align="right">1000</td>
<td align="right">1560</td>
<td align="right">1823</td>
<td align="right">2762</td>
</tr>

<tr>
<td align="right">10000</td>
<td align="right">9120</td>
<td align="right">9776</td>
<td align="right">14104</td>
</tr>

<tr>
<td align="right">40000</td>
<td align="right">28869</td>
<td align="right">32331</td>
<td align="right">39549</td>
</tr>

<tr>
<td align="right">50000</td>
<td align="right">36454</td>
<td align="right">37172</td>
<td align="right">50099</td>
</tr>

<tr>
<td align="right">100000</td>
<td align="right">68586</td>
<td align="right">74304</td>
<td align="right">95410</td>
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
<td align="right">4343</td>
<td align="right">4738</td>
<td align="right">9546</td>
</tr>

<tr>
<td align="right">100</td>
<td align="right">26010</td>
<td align="right">24619</td>
<td align="right">35196</td>
</tr>

<tr>
<td align="right">1000</td>
<td align="right">227232</td>
<td align="right">219247</td>
<td align="right">308975</td>
</tr>
</table>

**Source Code:** Source code for producing these results is available [here](https://github.com/downloads/impetus-opensource/Kundera/Perf_I81211_c.jar).

**Steps to run:**

1. Download jar.
2. java -jar <PATH to jar> {Number of records} {client type} {process mode} { number of threads} -Xmx1024m -XX:MaxPermSize=128m (e.g. java -jar /home/impadmin/workspace/Perf_I81211_c.jar 1  pelops b -Xmx1024m -XX:MaxPermSize=128m

 {client type} => 1) Pelops 2) kundera 3) Hector
 {process mode} => 1)c(Cnoncurrent) 2) b(Bulk) 3)cb(Concurrent+Bulk)


## Disclaimer:
Above mentioned results are on the specified environment and use case and might have different outcome in other cases.