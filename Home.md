### Extended example

```swift
let fileWatcher = FileWatcher(["~/Desktop/test/".tildePath])
        
fileWatcher!.callback = { /*[weak self]*/ event in//<--The weak self part enables you to interact with your app in a safe manner, not required
    Swift.print(self?.someVariable)//Outputs: a variable in your current class
    Swift.print(event.description)//Outputs: a description of the file change
}

filewatcher.start() // start monitoring
```

### Eonist Dev notes:

http://stylekit.org/blog/2016/04/07/Live-edit/

### Wants:

- Better structure
- More CI bots 🤖 
- enum event types
- Ability to Alter WatchList on the fly
- More code examples
- Support for running FileWatcher on. background thread


Syntax idea:   
```swift
let fileWatcher = FileWatcher("url"){ 
    ...
}
```