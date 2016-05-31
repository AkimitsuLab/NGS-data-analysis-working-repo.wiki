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