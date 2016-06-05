## Links
染色体のある領域と別の領域を線で結ぶ。 
linksで指定するファイルのフォーマットは以下のとおり。
```
hs1 465 30596 hs2 114046768 114076456
hs1 486 76975 hs15 100263879 100338121
hs1 486 30596 hs9 844 30515
``` 
1. chromsome number1  
2. start site1  
3. end site1  
4. chromsome number2  
5. start site2  
6. end site2  

`<links>`ブロック内に記述。
```
<links>

<link>
file          = data/5/segdup.txt
radius        = 0.8r
bezier_radius = 0r
color         = black_a4
thickness     = 2
</link>

</links>
```
`file`でLinksの定義ファイルを指定し読み込む。  
`radius`で線を書き始める位置を指定。  
`bezier_radius`で線が曲がるポイントを指定。  
`color`で色を選択。  
`thickness`で線の太さを指定。  

## Rules
`<links>`ブロック内で指定。
```
<rules>

<rule>
...
</rule>

<rule>
...
</rule>

...

</rules>
```
rulesにはconditionsがあり、if文のようにまず１つ目のruleのconditionの条件を満たしているかどうか判断され、そのruleが適応される。conditionsを満たしていない場合、次のruleが適応される。

```
# The decision chain is composed of one or more <rule> blocks.

<rule>
# Each rule has a condition, formatting statements and an optional
# 'flow' statement. If the condition is true, the rule is applied to
# the data point and no further rules are checked (unless
# flow=continue). If the condition is false, the next rule is checked.
#
# var(X) referrs to the value of variable X for the data point. Here 'intrachr' means intra-chromosomal.

condition     = var(intrachr)

# Any links that are intra-chromosomal will not be shown. Further rules are not tested.

show          = no

</rule>
```
`condition`に`var(intrachr)`が指定されており、linksの相手が同じ染色体同士であるかどうか判断している。異なる染色体同士であった場合、次のruleが適応される。  
`show`がnoになっているので、上記の`condition`の条件を満たすペア(links)は表示しないという設定になっている。

次の例を見てみる。
```
<rule>

# This rule is applied to all remaining links, since its condition is always true.

condition     = 1

# The color of the link is set to the 2nd chromosome in the link
# coordinate (link's end). Here eval() is required so that the
# expression var(chr2) is evaluated (we want the result of var(chr2),
# not the color named "var(chr2)"). Note that for conditions,
# evaluation is automatic, but required for all other parameters.

color         = eval(var(chr2))

# After this rule is applied, the rule chain continues.

flow          = continue
</rule>
```
`condition`が`1`になっていることから、常に`condition`がTrue、つまりこのruleは常に適応されることを意味している。  
`color`で`eval(var(chr2))`を指定することで、色を指定するのではなくchromosome2上のlinksに色をつける。  
`flow = continue`とすることで、このruleが適応された後も、続く他のrules（rule chain）を評価する。

最後の例。
```
<rule>
# If the link's start is on hs1...
condition     = from(hs1)
# ...set the radial position of the link's start to be close to the ideogram.
radius1       = 0.99r
</rule>

<rule>
# Same as the rule above, but applies to the end of the link.
condition     = to(hs1)

# 'radius2' (like chr2, start2, end2) refers to the variable 'radius' of the end of the link.
radius2       = 0.99r
</rule>
```
chromosome1からchromosome1まで、linksの`radius`に0.99rを適応させる。