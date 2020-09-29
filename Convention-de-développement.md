Dans ce document, sauf si spécifié, le terme ``objet`` renvoie non pas à la notion d'instances de classe mais d'entités Java (classes, fonctions, attributs...).

## Conventions de nommage

<table>
<thead>
<tr>
<th style="text-align:center">Objet concerné</th>
<th style="text-align:center">Convention</th>
<th style="text-align:center">Exemple</th>
</tr>
</thead>
<tbody>
<tr>
<td rowspan=3 style="text-align:center">Tout identifiant</td>
<td style="text-align:center">En anglais</td>
<td rowspan=3 style="text-align:center"><code>getIterator</code></td>
</tr>
<tr>
<td style="text-align:center">Plus long que 3 lettres<br/>Sauf variables d'itération (<code>i</code>)</td>
</tr>
<tr>
<td style="text-align:center">Nom significatif</td>
</tr>
<tr>
<td style="text-align:center">Nom de variables</td>
<td style="text-align:center">Lower Camel Case</td>
<td style="text-align:center"><code>foo</code>, <code>fooBar</code></td>
</tr>
<tr>
<td style="text-align:center">Nom de constantes</td>
<td style="text-align:center">Upper Snake Case</td>
<td style="text-align:center"><code>FOO</code>, <code>FOO_BAR</code></td>
</tr>
<tr>
<td style="text-align:center">Nom de classes</td>
<td style="text-align:center">Upper Camel Case</td>
<td style="text-align:center"><code>Foo</code>, <code>FooBar</code></td>
</tr>
<tr>
<td style="text-align:center">Nom de packages</td>
<td style="text-align:center">Lower Snake Case</td>
<td style="text-align:center"><code>foo</code>, <code>foo_bar</code></td>
</tr>
<tr>
<td style="text-align:center">Package racine</td>
<td style="text-align:center">Nom de domaine inversé<br/>suivi du nom du projet</td>
<td style="text-align:center"><code>fr.istic.scanexam</code></td>
</tr>
<tr>
<td rowspan=2 style="text-align:center">Nom de fonctions</td>
<td style="text-align:center">Lower Camel Case</td>
<td rowspan=2 style="text-align:center"><code>getFoo</code>, <code>defineBar</code></td>
</tr>
<td>Commence par un verbe d&#39;action</td>
<tr>
<td style="text-align:center">Opérateurs binaires</td>
<td style="text-align:center">Doit être entouré de deux espaces</td>
<td style="text-align:center"><code>a + b</code>, <code>a || b</code></td>
</tr>
<tr>
<td style="text-align:center">Séparateurs</td>
<td style="text-align:center">Doit être suivi d'un espace</td>
<td style="text-align:center"><code>a, b</code>, <code>a; b</code></td>
</tr>
</tbody>
</table>

## JavaDoc

Quoi documenter ?
* Les Classes (Enums/Interfaces/Records)
* Les Attributs
* Les Fonctions

Comment ?
* Entièrement en Français
* Tout objet cité doit être précédé d'une courte phrase le décrivant
* Éviter les phrases trop longues

## Git

* Ne pas commit du code qui ne compile pas
* Mettre des messages de commits explicatifs
* Ne pas dépasser les 50 caractères


