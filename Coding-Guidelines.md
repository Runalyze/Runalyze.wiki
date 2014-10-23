## Dokumentation
* Die Dokumentation erfolgt nach phpDoc (​[Beispiel](http://manual.phpdoc.org/HTMLSmartyConverter/HandS/phpDocumentor/tutorial_tags.param.pkg.html))
* Alle Klassen/Funktionen/Klassen?-Variablen sollten einen entsprechenden Dokumentations-Block erhalten
* Mithilfe der Dokumentation wird die Arbeit in bspw. Eclipse enorm erleichtert

## Kommentare
* Nach dem Clean-Code-Handbook gelten Kommentare (abgesehen von phpDoc) als unerwünscht
* Wenn ein Kommentar zum Beschreiben einer Funktion/Variable? benutzt wird, sollte stattdessen die Funktion/Variable? umbenannt werden

## NamingConvention
* Alle Variablen/Funktionen/Klassen? sollten englische Namen tragen (Noch nicht überall umgesetzt, vor allem die Datenbank)

class NewClass {}
function getName() {}
NEW_CONSTANT;
$Object;
$normal_var;

## MySql

DB::getInstance()->exec('...');
DB::getInstance()->query(...')->fetch();
DB::getInstance()->query('...')->fetchAll();
$Statement = DB::getInstance()->prepare('...');
$Statement->bindValue('name', "value");
$Statement->bindParam('name', $param);
$Statement->execute();
$Statement->fetch();

## Error

Error::getInstance()->addError();
Error::getInstance()->addWarning();
Error::getInstance()->addTodo();

## Beispielcode: Einrückungen etc.
function doSomething($task = '', $doMore = false) {
        if ($doMore === true)
                doMore();

        if ($task != '') {
                startTask($task);
                endTask();
        }
}

* saubere Einrückungen (mit Tabs) nach bisherigem Prinzip
* Zeilenumbrüche bei deutlich zu langen Zeilen