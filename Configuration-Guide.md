## **This information is related to the upcoming PlayTimes update v1.5.**

## prefix
Prefix will show before 'player-not-found' & 'player-never-joined' messages <br>
`prefix: "&7[&b&lPlayTimes&7]"` <br>
To completely remove the prefix change the value to:
`prefix: ""`

## use-papi-placeholders
  Only enable this if you are using PAPI holders in PlayTimes <br>
  If you want to use PlayTimes placeholders in other plugins... <br>
  Just download PAPI and it will *automatically* register <br>
`use-papi-placeholders: true` [true/false]
<br> More placeholder info found here: https://github.com/CodedRed-Spigot/PlayTimes/wiki/Placeholders

## playtime settings

First I'll mention the `format`, `locale`, and `timezone`. <br>
```
playtime:
  format: "HH:mm:ss"
  locale: "US"
  timezone: "CDT"
```
### `format` is fully customizable. <br>
Some examples of format usages: <br>
<img src="https://imgur.com/u1Ivn8H.png" width=450 alt="Example Chart" title="Format Examples">
<br> Additional information can be found here: https://docs.oracle.com/javase/8/docs/api/java/text/SimpleDateFormat.html

### <br> Next, `locale`. 
<br> Some popular locale values are:
```
en-US
en-CA
en-IN
en-AU
zh-HK
zh-TW
fi-FR
de-DE
es-ES
es-MX
```
<br> A **complete** list of all locale options can be found here: https://www.oracle.com/java/technologies/javase/jdk8-jre8-suported-locales.html
<br> Additional information about Locale can be found here: https://docs.oracle.com/javase/8/docs/api/java/util/Locale.html

### `timezone`
A complete list of all timezone options can be found here: https://garygregory.wordpress.com/2013/06/18/what-are-the-java-timezone-ids/
<br> Some popular options are:
```
CDT
EST
UCT
GMT
MST
```



