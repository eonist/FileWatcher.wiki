# class FileWatcher

Watches for file changes in a list of filePath(s) NOTE: If you specify folder path(s) then every descendant folder is also “watched”

NOTES
- You could stop and start to restart
- The nice thing about FSEvents is that you just need to watch one folder and you will be notified of any changes that occur anywhere in the subfolder hierarchy of that folder
- lots of info on FSEVent: https://developer.apple.com/library/mac/documentation/Darwin/Reference/FSEvents_Ref/index.html#//apple_ref/c/tdef/FSEventStreamCallback
- The collaboration that led to FileWatcher: https://raw.githubusercontent.com/stylekit/img/master/FileWatcher.pdf
- Future upgrade: https://lists.swift.org/pipermail/swift-users/Week-of-Mon-20170123/004516.html NOTE: File-watcher can be locally scoped 👌
- FUN-FACT: Dropbox also uses FSEvents to watch the change inside the Dropbox folder.
- EXAMPLE:
    `fileWatcher!.callback = { [weak self] event in
       Swift.print(self?.temp);
       Swift.print(event.description)
     }`
// <– this is the closure that would print the fileChange event and also be able to interact with the app. The temp var is a temp var in the calling class to demonstrate that the closure is able to interact with the app as well. the unknown self part avoids strong reference cycles