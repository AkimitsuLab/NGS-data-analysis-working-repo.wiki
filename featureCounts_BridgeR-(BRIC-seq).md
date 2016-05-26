## featureCounts-BridgeR workflow
```
INPUTS:  featureCounts-BridgeR_test.sh   -->   BridgeR_5C_HalfLife_calculation_R2_selection.txt
         sample_table.txt                
```

### 注意点
BRIC-seqデータを解析するRライブラリ「BridgeR」は、ggplot2 (<=1.0.1)のバージョンでのみ動作する。
古いバージョンのggplot2をインストールする方法は以下のとおり。
```
install.packages("devtools")
devtools::install_version("ggplot2", version = "1.0.1")
```