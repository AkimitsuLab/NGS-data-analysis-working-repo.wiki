## Links
染色体のある領域と別の領域を線で結ぶ。  
`<links>`ブロック内に記述。
```
<links>

<link>
file          = data/5/segdup.txt
radius        = 0.8r
bezier_radius = 0r
color         = black_a4
thickness     = 2
</link>

</links>
```
`file`でLinksの定義ファイルを指定し読み込む。  
`radius`で線を書き始める位置を指定。  
`bezier_radius`で線が曲がるポイントを指定。  
`color`で色を選択。  
`thickness`で線の太さを指定。  

## Rules
`<links>`ブロック内で指定。
```
<rules>

<rule>
...
</rule>

<rule>
...
</rule>

...

</rules>
```
