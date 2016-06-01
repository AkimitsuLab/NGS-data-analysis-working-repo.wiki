詳しくは本家のチュートリアルを参照のこと。  
[Circos Tutorials](http://circos.ca/documentation/tutorials)
## 基本
### KARYOTYPE
染色体の名前、サイズ、色を定義するためのファイルであり、必ず指定しなければなりません。
```
karyotype = data/karyotype/karyotype.human.txt
```
ヒトやマウスなど、あらかじめ用意したkaryotypeがcircosの中に入っています。  
サポートされていない種のkaryotypeを書きたい場合は、下記を参照のこと。  
[karyotypeの詳細](http://circos.ca/documentation/tutorials/ideograms/karyotypes/)

### SPACING
`<spacing>`ブロック中に、染色体同士でどれだけ間隔を開けるか設定することができる。  
ここで、`r`とは「円周」を意味しており、下記の設定では円周の「0.5%分」間隔を開けるという意味。
```
<spacing>
default = 0.005r
</spacing>
```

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
`radius`で染色体の円の大きさ（ポジション）を指定している。  
`thickness`で厚みを指定している。`p`はピクセル(pixel)を意味している。  
`fill`をYesにすると、karyotypeで指定されている各染色体の色を使用する。  
`stroke_color`は縁の色を指定する。
`stroke_thickness`は縁の太さを指定する。  
![](https://github.com/AkimitsuLab/NGS-data-analysis-working-repo/blob/master/img/Circos%20Tutorials_%20Quick%20Start%20-%20Hello%20World%20__%20CIRCOS%20Circular%20GenomeingData%20Visualization%20-%20Google%20Chrome%202016-06-01%2020.39.50.png)
[色の選択についての詳細](http://www.circos.ca/documentation/tutorials/configuration/configuration_files/)  