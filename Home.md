**Postup níže zatím není funkční. Musí ještě proběhnout přejmenování balíčku.**

## Popis ##

Nette doplněk (vyžaduje Nette 2.3 a PHP 5.4) s podporou DI. Zajišťuje výpis informací o jednotkách ze Skautisu. Pro zobrazení map využívá API *mapy.cz* a náborové informace o jednotkách. Výpis informací je cacheován, aby nedošlo k přetěžování Skautisu. Dobu cachování je možné nastavit, stejně jako některé další vlastnosti (vizte níže).

Obsahuje dvě hlavní komponenty:

* **SubunitsMapControl** - vypíše mapu podřízených jednotek na základě zveřejněných náborových informací
* **UnitDetailsControl** - vypíše kontaktní informace o jednotce, včetně mapy kluboven

## Instalace ##

Obě komponenty jsou spojeny do jednoho celku, preferována je instalace pomocí composeru:


```
composer require skautis/skautis-unit-contacts

```

Jako jedna ze závislostí se vám stáhne i knihovna pro práci se Skautisem a rozšíření pro Skautis v Nette. Ty je nutné nakonfigurovat v *app/config.neon*:

```
extensions:
        skautis: Skautis\Nette\SkautisExtension

skautis:
	applicationId : *vaše appId, které obdržíte od správců Skautisu*

```


Pro správné zobrazení map je potřeba do kódu vašich stránek vložit skript, který se nachází v souboru 
```
src/assets/unitMap.js

```
Způsob vložení je na vás, můžete využít assets loader nebo soubor prostě zkopírovat do adresáře přístupného z webu a do stránek vložit *<script>* tag. API *mapy.cz* bude poté připojeno automaticky, není již nutné ho připojovat zvlášť.

Nyní je čas komponenty pomocí DI začlenit do Nette. Do *app/config.neon* přidáme rozšíření:

```
extensions:
    unitDetails: Basnik\SkautisUnitContacts\Extension
```

A je to. Můžeme zkusit komponenty použít.

## Použití ##

**SubunitsMapControl**

Nejprve komponentu umístíme do šablony, kde ji chceme vykreslit:

```
{control myMap 1234}
```
Kde *1234* je Id_Unit jednotky, jejíž podjednotky chceme na mapě vykreslit. Toto Id jednoduše zjistíme z url adresy ve Skautisu, když si otevřeme detail cílové jednotky.

Nyní musíme definovat komponentu samotnou. To se dělá nejčastěji v presenteru, ke kterému výše zmíněná šablona patří:

```
protected function createComponentMyMap(){
   return $this->skautisMapFactory->create();	
}
```

Pro správné fungování si ale ještě musíme injektovat továrnu *skautisMapFactory*:

```
class MyPresenter extends OtherPresenter{

    /** @var \Basnik\SkautisUnitContacts\ISubunitsMapControlFactory */
    protected $skautisMapFactory;

    public function __construct(\Basnik\SkautisUnitContacts\ISubunitsMapControlFactory $mapFactory) {
        parent::__construct();
		
        $this->skautisMapFactory = $mapFactory;
    }
}
```

Mapy od Seznamu vyžadují definovanou výšku elementu, kde se mají zobrazovat, pro začátek tedy do našeho css souboru se styly vložíme následující:
```
.map{
    height:380px;
}
```

**UnitDetailsControl**

Postup je v podstatě stejný. Jako parametr předáme id jednotky, jejíž detail chceme vypsat:
```
{control unitDetails 1234}
```

a pro vytvoření komponenty si injektujeme jinou továrnu:

```
\Basnik\SkautisUnitContacts\IUnitDetailControlFactory
```


## Konfigurace ##

**Doba cachování**

Standardní doba, po kterou se data ze Skautisu cachují, jsou 2 dny. Pokud potřebujeme nastavit delší, nebo naopak kratší, můžeme délku *v minutách* nastavit jako druhý parametr komponentě v šabloně:

```
{control myMap 1234,60}

```
Toto bude údaje cachovat pouze 60 minut. Postup funguje na obě komponenty.

**Šablona pro výpis komponenty**

Pokud vám nevyhovuje výchozí způsob výpisu, můžete si jednoduše šablonu změnit na svoji:

```
protected function createComponentMyMap(){
   $myMap = $this->skautisMapFactory->create();	
   $myMap->setTemplateFile(__DIR__."/path/to/your/template.latte");
   return $myMap;
}

```
Toto rovněž funguje pro obě komponenty.

**headingCallback a descCallback**

Protože v mapě většinou chceme měnit podobu vyskakovacího okna nad body a bylo by zbytečné kvůli tomu přetěžovat celou šablonu, můžeme si při vytváření komponenty definovat i callbacky, které se použijí při konstrukci tohoto okna. Callback vždy jako parametr dostane data odpovídajícího bodu v mapě, tak jak byla obdržena ze Skautisu.

```
protected function createComponentMap(){
    $map = $this->skautisMapFactory->create();
    $map->setDescCallback(function($realty){ // nastavuje tělo vyskakovacího okna
         // zde můžete dělat, co potřebujete, nezapomeňte popis na konci vrátit.
         $desc = "můj popis je: ";
         $desc .= $realty->Realty_Description;
         return $desc;
    });
    $map->setHeadingCallback(function($realty){ // nastavuje nadpis vyskakovacího okna
         return "Můj nadpis";
    });
    return $map;
}
```

## Troubleshooting ##

Pokud něco nefunguje, jak má, nebo si s něčím nevíte rady a potřebujete poradit, založte [issue](https://bitbucket.org/basnik/skautis-unit-contacts/issues/new). Řešení vašeho problému pak může pomoci i někomu jinému :)

Pull requesty jsou samozřejmě také vítány :)