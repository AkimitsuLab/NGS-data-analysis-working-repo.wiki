## 特定の染色体を指定する
Ideogramで特定の染色体を選択するためには、`chromosomes_display_default`をnoにしておく必要がある。
```
chromosomes_display_default = no
```
染色体はcaryotypeで定義している染色体の名称で指定する。  
* セミコロンで区切って各染色体を指定する。
* 正規表現を利用して指定する。
* 上記２つのミックス。
* `-`を使うと、その染色体を除くことを意味する。
```
chromosomes = hs1;hs2;hs3;h4        => chr1,chr2,chr3,chr4
# The $ anchor is necessary, otherwise chromosomes like hs10, hs11 and
# hs20 are also matched.
chromosomes = /hs[1-4]$/            => chr1,chr2,chr3,chr4
chromosomes = /hs[1-4]$/;hs10;hs11  => chr1,chr2,chr3,chr4,chr10,chr11
chromosomes = /hs[1-4]$/;-hs3       => chr1,chr2,chr4
```
### 大きさ
```
# hs1 0.25x zoom
# hs2 2.00x zoom
chromosomes_scale   = hs1=0.25,hs2=2.0

# hs1 25% of figure
# hs2 50% of figure
chromosomes_scale   = hs1=0.25r,hs2=0.50r

# hs1,hs2 distributed evenly within 50% of figure (each is 25%)
chromosomes_scale   = /hs[12]/=0.5rn

# all ideograms distributed evenly within entire figure
chromosomes_scale   = /./=1rn
```

### 反転
```
chromosomes_reverse = /hs[234]/
```

### 色
```
chromosomes_color   = hs1=red,hs2=orange,hs3=green,hs4=blue

<colors>
chr1* = red
chr2* = orange
chr3* = green
chr4* = blue
</colors>
```

### 位置
```
chromosomes_radius  = hs4:0.9r
```