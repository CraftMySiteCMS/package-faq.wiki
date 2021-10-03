Si vous souhaitez utiliser le package FAQ pour votre thème veuillez suivre ce rapide tutoriel.

Tout d'abord vous devez créer un dossier **faq** dans le dossier views de votre thème, voici un exemple de chemin:
_"public/themes/Sampler/views/faq"_

Dans ce dossier vous devez créer le fichier main (qui va vous créer la page monsite.fr/faq), voici la syntaxe à respecter:
_main.view.php_


Voici un exemple de code pour afficher toutes les FAQ qui sont stockés dans votre base de donnée:

```php
 
 <?php foreach ($faqList as $faq) : ?>
        <ul>
            <li><strong><?= $faq['question'] ?></strong></li> 
            <ol><?= $faq['response'] ?></ol>
        </ul>
 <?php endforeach; ?>
```

Et voici le résultat de notre code:
![](https://teyir.fr/cms/screens-wiki/wiki-faq1.png)

