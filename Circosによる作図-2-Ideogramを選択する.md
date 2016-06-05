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
chromosomes = hs1;hs2;hs3;h4
chromosomes = /hs[1-4]$/
chromosomes = /hs[1-4]$/;hs10;hs11
chromosomes = /hs[1-4]$/;-hs3
```