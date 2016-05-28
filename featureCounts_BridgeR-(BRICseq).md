## featureCounts-BridgeR workflow
```
INPUTS:  featureCounts-BridgeR_test.sh   -->   OUTPUTS:  BridgeR_5C_HalfLife_calculation_R2_selection.txt
         sample_table.txt                
```
### 実行例
```
./featureCounts-BridgeR_test.sh sample_table.txt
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
BRIC-seqデータの解析に使うRパッケージ「BridgeR」は、ggplot2 (<=1.0.1)のバージョンでのみ動作する。
古いバージョンのggplot2をインストールする方法は以下のとおり。
```
install.packages("devtools")
devtools::install_version("ggplot2", version = "1.0.1")
```

### RとRパッケージのバージョン（動作確認済）
```
> sessionInfo()
R version 3.2.1 (2015-06-18)
Platform: x86_64-unknown-linux-gnu (64-bit)
Running under: Red Hat Enterprise Linux ComputeNode release 6.7 (Santiago)

locale:
 [1] LC_CTYPE=ja_JP.UTF-8       LC_NUMERIC=C
 [3] LC_TIME=ja_JP.UTF-8        LC_COLLATE=ja_JP.UTF-8
 [5] LC_MONETARY=ja_JP.UTF-8    LC_MESSAGES=ja_JP.UTF-8
 [7] LC_PAPER=ja_JP.UTF-8       LC_NAME=C
 [9] LC_ADDRESS=C               LC_TELEPHONE=C
[11] LC_MEASUREMENT=ja_JP.UTF-8 LC_IDENTIFICATION=C

attached base packages:
[1] methods   stats     graphics  grDevices utils     datasets  base

other attached packages:
[1] ggplot2_1.0.1 BridgeR_0.2

loaded via a namespace (and not attached):
 [1] Rcpp_0.12.5      digest_0.6.9     mime_0.4         MASS_7.3-45
 [5] R6_2.1.2         chron_2.3-47     grid_3.2.1       plyr_1.8.3
 [9] xtable_1.8-2     gtable_0.2.0     magrittr_1.5     scales_0.4.0
[13] stringi_1.0-1    reshape2_1.4.1   data.table_1.9.6 proto_0.3-10
[17] outliers_0.14    tools_3.2.1      stringr_1.0.0    munsell_0.4.3
[21] shiny_0.13.1     httpuv_1.3.3     colorspace_1.2-6 BSDA_1.01
[25] htmltools_0.3.5
```