### Hints
#### Highlight broken packages
1. New flat package list
2. Enter new filter by pressing **G**:
```
pattern(~b => Broken, ?true => Not broken)
```
#### More interesting highlight
```
pattern(!~Autopic => Absent, ~b => Broken, ?true => Not broken)
```
#### Highlight installed packages which should be upgraded to specific version
```
pattern(~U !~o ~V<version>)
```
#### Backup package selections
```
cp /var/lib/aptitude/pkgstates /var/lib/aptitude/pkgstates.bak
```
#### Download only mode
```
aptitude -d
```
#### Upgrade by version
```
aptitude safe-upgrade '?version(4:3.5.13)'
```
Upgrades all packages of version 4:3.5.13.

#### Don't delete unused
```
aptitude -o Aptitude::Delete-Unused=false
```
## Config
### Aptitude::ProblemResolver::
#### SolutionCost
The cost of a solution produced by the interactive dependency resolver is a value that aptitude uses to determine how “bad” that solution is. Solutions that are “better” are always displayed before solutions that are “worse”. 
[See manual.](https://www.debian.org/doc/manuals/aptitude/ch02s03s04.en.html)
```
Aptitude::ProblemResolver::SolutionCost "removals, canceled-actions";
```

#### StepLimit
Default: 5000  
The maximum number of “steps” which should be performed by the problem resolver on each attempt to find a solution to a dependency problem. Decreasing this number will make aptitude “give up” sooner; increasing it will permit the search for a solution to consume much more time and memory before it is aborted. **Setting StepLimit to 0 will disable the problem resolver entirely.** The default value is large enough to accomodate commonly encountered situations, while preventing aptitude from “blowing up” if an overly complicated problem is encountered. (note: this applies only to command-line searches; in the visual interface, the resolver will continue working until it reaches a solution)

### Acquire::
#### Retries
Number of retries to perform. If this is non-zero APT will retry failed files the given number of times.

#### Queue-Mode
Queuing mode; Queue-Mode can be one of host or access which determines how APT parallelizes outgoing connections.  host means that one connection per target host will be opened, access means that one connection per URI type will be opened.

#### http::Dl-Limit
Accepts integer values in kilobytes, to throttle download speed and not slow down your browsing/email/etc. when updating. The default value is 0 which deactivates the limit and tries uses as much as possible of the bandwidth. If enabled, it will disable apt-get's parallel downloading feature.

## Links
* [Customizing the Package List](https://www.debian.org/doc/manuals/aptitude/ch02s05s01.en.html)
* [Search Term Reference](https://www.debian.org/doc/manuals/aptitude/ch02s04s05.en.html)

## Known issues
https://github.com/midenok/linux/issues/10