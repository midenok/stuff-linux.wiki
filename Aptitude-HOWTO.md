##### Highlight broken packages
1. New flat package list
2. Enter new filter by pressing **G**:
```
pattern(~b => Broken, ?true => Not broken)
```
##### More interesting highlight
```
pattern(!~Autopic => Absent, ~b => Broken, ?true => Not broken)
```
##### Highlight installed packages which should be upgraded to specific version
```
pattern(~U !~o ~V<version>)
```
##### Backup package selections
```
cp /var/lib/aptitude/pkgstates /var/lib/aptitude/pkgstates.bak
```
##### Download only mode
```
aptitude -d
```
##### Config
[Costs in the interactive dependency resolver](https://www.debian.org/doc/manuals/aptitude/ch02s03s04.en.html)
```
aptitude::ProblemResolver::SolutionCost "removals, canceled-actions";
```
##### Links
* [Customizing the Package List](http://algebraicthunk.net/~dburrows/projects/aptitude/doc/en/ch02s04s01.html)
* [Search Term Reference](http://algebraicthunk.net/~dburrows/projects/aptitude/doc/en/ch02s03s05.html)

##### Known issues
https://github.com/midenok/linux/issues/10