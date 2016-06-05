## テキスト
ヒストグラムの時と同様に、`<plot>`ブロックで指定。
```
<plot>
type  = text
file  = data/6/genes.labels.txt
r1    = 0.8r
r0    = 0.6r
...
</plot>
```
`type`でテキストを指定。  
`file`でデータをインポート。  
`r0`と`r1`で表示範囲を指定。  

各種パラメータ。
```
# For a list of fonts, see etc/fonts.conf in the Circos distribution.
label_font = light
label_size = 12p

# padding  - text margin in angular direction
# rpadding - text margin in radial direction
rpadding   = 5p

# Short lines can be placed before the label to connect them to the label's position. 
#This is most useful when the labels are rearranged.
show_links     = no
link_dims      = 0p,2p,5p,2p,2p
link_thickness = 2p
link_color     = black
```
`rpadding`で余白の設定。  
linkと関連付けられるらしいが、パラメータの意味がよくわからない…。

## Ruleの指定
valueに`a`が含まれている場合`bold`で表示、`b`が含まれている場合`blue`色をつける。
```
<rules>

<rule>
condition  = var(value) =~ /a/i
label_font = bold
flow       = continue
</rule>

<rule>
condition  = var(value) =~ /b/i
color      = blue
</rule>

</rules>
```
