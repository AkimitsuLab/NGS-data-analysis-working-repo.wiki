## featureCounts->BridgeR workflow
```
INPUTS:  featureCounts-BridgeR_test.sh   -->   OUTPUTS:  BridgeR_5C_HalfLife_calculation_R2_selection.txt
         sample_table.txt                
```
### sample_table.txtの用意
sample_table.txtは下記のような構成になっている。
```
gtf,XXX.gtf
anno,XXX_symbol_type_list.txt
sample1,XXX.bam
sample2,YYY.bam
sample3,ZZZ.bam
```

### 注意点
BRIC-seqデータを解析するRライブラリ「BridgeR」は、ggplot2 (<=1.0.1)のバージョンでのみ動作する。
古いバージョンのggplot2をインストールする方法は以下のとおり。
```
install.packages("devtools")
devtools::install_version("ggplot2", version = "1.0.1")
```