## ヒートマップの作成
インポートするデータのフォーマットはヒストグラムの時と同様。  
```
<plot>
type  = heatmap
file  = data/5/segdup.hs1234.heatmap.txt
r1    = 0.89r
r0    = 0.88r

# Colors are defined by a combination of lists or CSV. Color lists
# exist for all Brewer palletes (see etc/colors.brewer.lists.conf) as
# well as for N-step hue (hue-sN, e.g. hue-s5 =
# hue000,hue005,hue010,...) and N-color hue (hue-sN, e.g. hue-3 =
# hue000,hue120,hue140).
color = hs1_a5,hs1_a4,hs1_a3,hs1_a2,hs1_a1,hs1

# If scale_log_base is used, the mapping is not linear, but a power law 
#
# n = N * f**(1/scale_log_base)
#
# When scale_log_base > 1 the dynamic range for values close to min is expanded. 
# When scale_log_base < 1 the dynamic range for values close to max is expanded. 
scale_log_base = 0.25
</plot>
```
LINEAR SCALINGとPOWER SCALINGがあり、Valueに応じて色分けすることができる。  
`etc/colors.conf`にデフォルトの色のバリエーションが設定されており、各パラメータはあとから変更が可能。グラデーションをどうするか自身で指定することができる。