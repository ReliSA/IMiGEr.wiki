# Formát DOT
DOT je jazyk popisující grafy. DOT grafy jsou typicky soubory s příponou _gv_ nebo _dot_. Grafy popsané tímto jazykem tvoří jeden textový soubor, ve kterém je uložen celý popis grafu. DOT podporuje popis orientovaných i neorientovaných grafů a umožňuje vrcholům a hranám přidávat atributy. Protože je jazyk navržen obecně, lze jím popsat libovolný graf a přidávat objektům grafu libovolné atributy. Atributy bývají využívány pro graﬁcký popis grafu, ale lze je využít pro uložení jakékoliv informace. 

## Neorientované grafy 
Nejjednodušší objekt, který může být popsán DOT formátem je neorientovaný graf. Neorientovaný graf umožňuje zobrazit jednoduché vazby mezi objekty jako např. přátelství mezi lidmi. Klíčové slovo graph značí začátek neorientovaného grafu. Po tomto klíčovém slově následuje jméno grafu. Dále uvnitř složených závorek následuje popis vrcholů a hran mezi nimi. Hrany jsou zapsány jako dvě pomlčky mezi vrcholy. Takto je zapsán jednoduchý neorientovaný graf: 
```
graph graphname { 
    a -- b -- c; 
    b -- d; 
}
```

## Orientované grafy
Podobně, jako neorientované grafy, lze popsat i orientované grafy. Orientovanými grafy lze popsat např. závislost balíčků programů. Způsob zápisu je velmi podobný zápisu neorientovaných grafů s tím rozdílem, že popis grafu začíná klíčovým slovem digraph a hrany mezi uzly jsou zapsány jako šipka (pomlčka a znak pro větší než). Tímto zápisem je popsán jednoduchý orientovaný graf:
```
digraph graphname { 
    a -> b -> c; 
    b -> d; 
}
```

## Atributy grafu
Atributy vrcholů a hran mohou nést různé informace o daném objektu. Atributy jsou zapisovány do hranatých závorek stylem klíč-hodnota. Příklad grafu s atributy:
```
graph graphname { 
   a [label="Foo"]; 
   a -- b -- c [color=blue];
   b -- d [style=dotted]; 
}
```

# Programová dokumentace
## Architektura
Plugin pro převod DOT formátu na JSON formát programu IMiGEr je naprogramován jako modul programu. Modul je vytvořen dle šablony, kterou lze najít ve kořenové složce projektu jako _imiger-plugin-template_. Pokud je modul vytvořen dle této šablony a jedna zvolená třída tedy implementuje rozhraní `IModule`, je plugin automaticky zobrazen na hlavní stránce programu IMiGEr.

## DOT loader
Jedna ze tří hlavních komponent modulu je DOT loader. Byla vytvořena abstraktní třída `BaseDOTLoader`  a následně její potomek `DigraphDOTLoader`. Abstraktní třída deﬁnuje, co má loader umět dělat. Loader ze zdrojového textu, ve kterém je zapsán graf ve formátu DOT musí umět vytvořit seznam vrcholů, hran a unikátních atributů. Pro naši implementaci loaderu `DigraphDOTLoader` byl použit parser DOT formátu _Digraph Parser_.

## Graph factory
Druhá z hlavních komponent je graph factory. Byla vytvořena abstraktní třída `BaseGraphFactory` a její potomek `GraphFactory`. Abstraktní třída definuje především metodu pro načtení dat, která bere jako parametr DOT loader a metodu pro vrácení objektu `Graph`, který představuje vytvořený graf. Tento výsledný objekt je následně serializován do JSONu.

## DOT
Tato třída implementuje rozhraní `IModule`. Metody z tohoto rozhraní vracejí název pluginu a výsledný JSON, který byl vytvořen převedením z DOT formátu.

# Ukázka využití DOT formátu
Při odinstalování programů z OS Debian jsou často mazány i další balíčky. Abychom věděli, které balíčky mají být odstraněny a jaké mají společné závislosti, lze využít grafu v DOT formátu a jeho následné zobrazení v IMiGEr. Program _debtree_ umí vytvořit graf ve formátu DOT, který obsahuje závislosti dotazovaného programu na ostatních balíčcích. Tento graf poté mužeme vizualizovat a upravovat v IMiGEr. Na následujícím obrázku je vidět, na jakých balíčcích je závislý _Midnight Commander_. Díky možnosti vyjmout vrchol lze vrchol představující _Midnight Commander_ odstranit a tím i zvýšit čitelnost grafu.

![Vizualizace závislostí programu Midnight Commander](https://github.com/ReliSA/IMiGEr/blob/master/documents/aswi-2019/DOT%20plugin/graph2.PNG)