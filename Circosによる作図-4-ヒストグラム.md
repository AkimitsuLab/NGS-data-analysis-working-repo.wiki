## データフォーマット
line plot, scatter plot, heat map and histogramは同じ下記のフォーマットを利用する。
```
#chr start end value [options]
hs3 196000000 197999999 71.0000
hs3 198000000 199999999 57.0000
hs4 0 1999999 28.0000
hs4 2000000 3999999 40.0000
hs4 4000000 5999999 59.0000
```

## plots
`<plots>`ブロックは以下のとおり。
```
<plots>

<plot>
type = histogram
...
</plot>

<plot>
type = histogram
...
</plot>

</plots>
```