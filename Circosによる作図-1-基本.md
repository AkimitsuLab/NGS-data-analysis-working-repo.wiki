## 基本
### KARYOTYPE
染色体の名前、サイズ、色を定義するためのファイルであり、必ず指定しなければなりません。
```
karyotype = data/karyotype/karyotype.human.txt
```
ヒトやマウスなど、あらかじめ用意したkaryotypeがcircosの中に入っています。  
サポートされていない種のkaryotypeを書きたい場合は、下記を参照のこと。  
[karyotypeの詳細](http://circos.ca/documentation/tutorials/ideograms/karyotypes/)



### IDEOGRAMS
各染色体の情報をどのように描写するか、そのパラメータを設定するのが、IDEOGRAMになります。  
`<ideogram>`ブロック中に記載することもできますし、別ファイルとして用意してインポートすることもできます。
```
<ideogram>
</ideogram>
```

```
<<include /path/to/ideogram.conf>>
```
例えば、ideogramは以下のようにして記述する。
```
<ideogram>

radius = 0.90r
thickness = 0.20p
fill = yes 
stroke_color = dgrey  
stroke_thickness = 2p  

</ideogram>
```
`radius`で染色体の円の大きさ（ポジション）を指定している。'r'は相対的な円の半径を意味している。  
`thickness`で厚みを指定している。`p`はピクセル(pixel)を意味している。  
`fill`をYesにすると、karyotypeで指定されている各染色体の色を使用する。  
`stroke_color`は縁の色を指定する。
`stroke_thickness`は縁の太さを指定する。  
![](https://github.com/AkimitsuLab/NGS-data-analysis-working-repo/blob/master/img/Circos%20Tutorials_%20Quick%20Start%20-%20Hello%20World%20__%20CIRCOS%20Circular%20GenomeingData%20Visualization%20-%20Google%20Chrome%202016-06-01%2020.39.50.png)
[色の選択についての詳細](http://www.circos.ca/documentation/tutorials/configuration/configuration_files/)  

### スペース
`<spacing>`ブロック中に、染色体同士でどれだけ間隔を開けるか設定することができる。  
ここで、`r`とは「円周」を意味しており、下記の設定では円周の「0.5%分」間隔を開けるという意味。
```
<spacing>
default = 0.005r
</spacing>
```

### ラベル
各染色体のエリアにラベル付けすることもできます。
```
# Minimum definition for ideogram labels.
show_label       = yes

# see etc/fonts.conf for list of font names
label_font       = default 
label_radius     = 1r + 75p
label_size       = 30
label_parallel   = yes
```
`show_label`をYesにすることで各染色体の名称を表示させることができます。  
`label_font`でフォントを指定する。defaultにすることで、デフォルトで指定されているフォントが自動的に割り当てられる。  
`label_radius`では、`r`で相対的な円の半径を指定するだけではなく、`p`を使った絶対値と組み合わせて指定することができる。  
`label_size`でラベルのサイズを指定する。  
`label_parallel`をYesにすることで、Ideogramに対して平行にラベルを表示させる。  

* `label_radius`のいろいろな指定の仕方
```
# relative to outer ideogram radius 
label_radius = 1.1r
label_radius = 0.8r

# absolute position
label_radius = 500p

# relative position with absolute offset
label_radius = 1r + 100p

# using image dimensions
label_radius = dims(image,radius) - 50p

# using ideogram position
label_radius = dims(ideogram,radius_outer) + 50p
label_radius = dims(ideogram,radius_inner) - 50p
```

### 補助目盛りとラベル
各染色体に対して、補助目盛りとラベルを表示させることができます。
`<ticks>`ブロック中に記載することもできますし、別ファイルとして用意してインポートすることもできます。
```
<ticks>

<tick>
</tick>

<tick>
</tick>
...

</ticks>
```

```
<<include /path/to/ticks.conf>>
```
表示の方法は以下のとおり。
```
# Minimum definition for tick marks and labels.
show_ticks          = yes
show_tick_labels    = yes
```
`show_ticks`をYesにすることで、補助目盛りを表示させることができます。
`show_tick_labels`をYesにすることで、補助目盛りのラベルを表示させることができます。

```
radius           = 1r
color            = black
thickness        = 2p
```
いつもの設定方法を踏襲してる。

```

# the tick label is derived by multiplying the tick position
# by 'multiplier' and casting it in 'format':
#
# sprintf(format,position*multiplier)

multiplier = 1e-6
```
表示するラベル（染色体の座標）は数字として大きいので、10,000,000や20,000,000の数字を0を切り捨てて、10や20として表示させる。1e-6ということは1,000,000で割った値を表示させるという意味。

```
# %d   - integer
# %f   - float
# %.1f - float with one decimal
# %.2f - float with two decimals
#
# for other formats, see http://perldoc.perl.org/functions/sprintf.html

format = %d
```
`format`を指定して、整数で表示したり、小数点を含めて表示させることができます。

```
<tick>
spacing        = 5u
size           = 10p
</tick>

<tick>
spacing        = 25u
size           = 15p
show_label     = yes
label_size     = 20p
label_offset   = 10p
format         = %d
</tick>
```
１つ目  
`u`は`chromosome_unit`を意味しており、5刻みで補助目盛りを表示させる。`multiplier`の効果で同じ5でも意味が変わってくるので注意。現在のサイズを把握しておくこと。  
２つ目  
先の補助目盛りとOverlayさせる形で表示。こっちではラベルも表示させる。より大きな間隔で補助目盛りなどを指定するのが普通。  
`label_offset`で表示させる場所を指定。大きいとより外側に表示させる。（`label_radius`は指定できない？）