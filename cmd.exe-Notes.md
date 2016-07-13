# cmd.exe Notes

## Windows
#### Clear Screen
    cls

#### Recursive String Search
    findstr /spin /c:"string" [files]

#### Recursive String Search - Detailed
    for /R %G in (*.jar) do @jar -tvf "%G" | find "string" > NUL && echo %G

## Maven
#### View Dependency Tree
    mvn dependency:tree

#### Copy Dependencies to a Location
    mvn dependency:copy-dependencies -DoutputDirectory=path/to/location/


## Git
#### Undo Last Commit
    git reset --soft HEAD~

#### Revert Initial Commit
    git update-ref -d HEAD

#### Stop Tracking a File that was Added to `.gitignore`
    git rm --cached <file>

#### List all Files not Tracked
    git ls-files --others --exclude-standard

#### Rename a File's Casing for git
    git mv -f oldCase NewCase
