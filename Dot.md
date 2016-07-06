``` GraphViz
digraph graphname {
overlap=false;
layout="dot";

concentrate=true
dir="forward";
splines=line;

	 node [shape=record];
    struct1 [label="<f0> left|<f1> mid&#92; dle|<f2> right"];
    struct2 [label="<f0> one|<f1> two"];
    struct3 [label="hello&#92;nworld |{ b |{c|<here> d|e}| f}| g | h"];
structF1 [label="{ {  <I980> Dani\nhallo| <I979> Madi\nhallo} | <F111> oo 11.11.11 }"];
structF2 [label="{ {  <I980> Alf\nhallo| <I979> Eli\nhallo} | <F111> oo 11.11.11 }"];
structF3 [label="{ {  <I980> Ernst\nhallo| <I979> Hildi\nhallo} | <F111> oo 11.11.11 }"];
structF4 [label="{ {  <I980> Patrick\nhallo| <I979> Manu\nhallo} | <F111> oo 11.11.11 }"];
structF5 [label="{ { <I981> Klara\nhallo|<I980> Dominik\nhallo| <I979> Maren\nhallo} | { <F111> oo 11.11.11|<F111> oo 11.11.11 } }"];
structF6 [label="{ {<I980> gi\nhallo| <I979> Gi\nhallo} | { <F111> oo 11.11.11 } }"];
structF7 [label="{ {  <I980> Oli\nhallo| <I979> Manu\nhallo} | <F111> oo 11.11.11 }"];
structF8 [label="{ {  <I980> Carsteb\nhallo| <I979> Biggi\nhallo} | <F111> oo 11.11.11 }"];
    struct1:f1 -> struct2:f0;
    struct1:f2 -> struct3:here;
    structF3:F111:s -> structF1:I979:n [tooltip="*11.11.11" weight=100 ];
    structF3:F111:s -> structF4:I980:n [tooltip="*11.11.11" ];
    structF3:F111:s -> structF5:I980:n [tooltip="*11.11.11" ];
    structF2:F111:s -> structF1:I980:n [tooltip="*11.11.11" weight=100];
    structF6:F111:s -> structF4:I979:n [tooltip="*11.11.11" ];
    structF2:F111:s -> structF7:I979:n [tooltip="*11.11.11"];
    structF2:F111:s -> structF8:I979:n [tooltip="*11.11.11" ];
    structF6:F111:s -> structF8:I980:n [tooltip="*11.11.11" ];
}

```
visualization e.g. in https://mdaines.github.io/viz.js/