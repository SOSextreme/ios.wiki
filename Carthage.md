##Installation
```java 
brew install carthage
```


##Usage
If you're building for OS X

1.Create a Cartfile that lists the frameworks you’d like to use in your project.
```java 
 vim Cartfile
```
2.Add ther Git repositories, specified with the git keyword:
```java 
git "https://enterprise.local/desktop/git-error-translations2.git"
```
3.Run `carthage update`. This will fetch dependencies into a Carthage/Checkouts folder and build each one.

4.On your application targets’ “General” settings tab, in the “Embedded Binaries” section, drag and drop each framework you want to use from the Carthage/Build folder on disk.