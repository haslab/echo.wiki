# Repository of examples

## Object/relational mapping

The *object-relational mapping* is a classical example on bidirectional transformations, that maps class diagrams to relational database schemes.

* [Simplified version](https://github.com/haslab/echo/tree/master/examples/pt.uminho.haslab.echo.examples/transformations/qvt/uml2rdbms_simple)
* [Version with associations and keys](https://github.com/haslab/echo/tree/master/examples/pt.uminho.haslab.echo.examples/transformations/qvt/uml2rdbms_keys)

## Expand/collapse state diagrams

This example relates hierarchical state machines with non-hierarchical state machines, by the expansion/collapsing of the diagrams.

* [Recursive version](https://github.com/haslab/echo/tree/master/examples/pt.uminho.haslab.echo.examples/transformations/qvt/hsm2nhsm_recursion_2mm)
* [Version with closure](https://github.com/haslab/echo/tree/master/examples/pt.uminho.haslab.echo.examples/transformations/qvt/hsm2nhsm_closure_2mm)

## Feature model/configuration selection

This multidirectional example relates multiple configuration models with a feature model that defines valid configuration.

* [Basic multidirectional version](https://github.com/haslab/echo/tree/master/examples/pt.uminho.haslab.echo.examples/transformations/qvt/fm2cfs_simple)

## Multiplicity taxonomy

This is a series of toy transformations designed to test the expressibility of Echo, inspired by the taxonomy for binary relations from the *Data Transformation by Calculation* tutorial by J. N. Oliveira.

<table><tr><td><ul>
<li>set-to-set (relation)</li>
<li>set-to-lone (simple)</li>
<li>set-to-some (entire)</li>
<li>set-to-one (function)</li>
<li>lone-to-set (injective)</li>
<li>lone-to-lone (simple and injective)</li>
<li>lone-to-some (representation)</li>
<li>lone-to-one (injection) </li>
<li>some-to-set (surjective)</li>
<li>some-to-lone (abstraction)</li>
<li><a href="https://github.com/haslab/echo/tree/master/examples/pt.uminho.haslab.echo.examples/transformations/qvt/multiplicities/some2some">some2some</a> (surjective and entire)</li>
<li><a href="https://github.com/haslab/echo/tree/master/examples/pt.uminho.haslab.echo.examples/transformations/qvt/multiplicities/some2one">some2one</a> (surjection)</li>
<li>one-to-set (injective and surjective)</li>
<li>one-to-lone (injective abstraction)</li>
<li><a href="https://github.com/haslab/echo/tree/master/examples/pt.uminho.haslab.echo.examples/transformations/qvt/multiplicities/one2some">one2some</a> (surjective representation)</li>
<li><a href="https://github.com/haslab/echo/tree/master/examples/pt.uminho.haslab.echo.examples/transformations/qvt/multiplicities/one2one">one2one</a> (bijection)</li>
</ul></td>
<td>
<img src="https://github.com/haslab/echo/raw/master/examples/pt.uminho.haslab.echo.examples/metamodels/multiplicities/images/taxonomy.png" alt="Relation taxonomy" width="500px">
</td></tr></table>