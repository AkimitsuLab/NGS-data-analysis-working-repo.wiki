## データフォーマット
line plot, scatter plot, heat map and histogramは同じ下記のフォーマットを利用する。
```
#chr start end value [options]
hs3 196000000 197999999 71.0000
hs3 198000000 199999999 57.0000
hs4 0 1999999 28.0000
hs4 2000000 3999999 40.0000
hs4 4000000 5999999 59.0000
```
データフォーマットからパラメータの設定を行うことができる。
```
# in data file
hs3 196000000 197999999 71.0000 fill_color=blue

# in data file
hs3 196000000 197999999 71.0000 id=abc

# in rule block
<rule>
condition  = var(id) eq "abc"
fill_color = blue
</rule>
```
上記ではいずれも、青色のヒストグラムを表示させる設定。  

## plots
`<plots>`ブロックは以下のとおり。
```
<plots>

<plot>
type = histogram
...
</plot>

<plot>
type = histogram
...
</plot>

</plots>
```

## ヒストグラム
```
<plot>
type = histogram
file = data/5/segdup.hs1234.stacked.txt
r1   = 0.99r
r0   = 0.92r
</plot>
```
`type`でヒストグラムを指定。  
`file`でファイルを指定。  
`r0`で内郭、`r1`で外郭の円の半径を指定。  

ビンの指定が染色体上で断続的に指定されているケース。
```
hs1 10 20 0.5
hs1 30 40 0.25

extend_bin = no | yes
```
ビンを連結させるかどうか。基本的にnoで構わない気がする。

### ヒストグラムの向き
外向きか内向きか設定できる。
```
orientation = in | out
```

### ヒストグラムのアウトライン
アウトラインを付けたくない場合は以下のように設定する。
```
thickness = 0p
```

## Ruleの使用
linksのときのようにruleを設定することができる。  
下記の例では、chromosome1の表示を消す。
```
<rule>
condition = on(hs1)
show      = no
</rule>
```
### Rulesのインポート
```
<rules>
<<include exclude.hs1.rule>>
</rules>
```

ヒストグラムでは下記のようにデフォルトの設定が決まっている。  
```
# etc/tracks/histogram.conf
color            = black
thickness        = 1
r1               = 0.89r
r0               = 0.8r
orientation      = out
```
rules内で設定を変更することもできる。
```
<rule>
condition  = on(hs1)
fill_color = blue
color      = vdblue
thickness  = 2p
</rule>
```
`color`外郭の線の色と`fill_color`塗りつぶす色の設定が異なることに注意。  

### Stacked histogram
Valueが複数ある場合、Circosは自動的にそのファイルフォーマットをStacked histogramとして認識する。
```
#chr start end value,value,value,... [options]
...
hs3 196000000 197999999 0.0000,7.0000,64.0000,0.0000
hs3 198000000 199999999 21.0000,6.0000,18.0000,12.0000
hs4 0 1999999 5.0000,3.0000,1.0000,19.0000
hs4 2000000 3999999 1.0000,6.0000,16.0000,17.0000
hs4 4000000 5999999 1.0000,13.0000,25.0000,20.0000
```
```
fill_color  = hs1,hs2,hs3,hs4
```
複数の積算ヒストグラムとして表示することができ、ここではfill_colorの値として各染色体に対応する色を指定している。