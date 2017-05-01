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

## func start()
	
Start listening for FSEvents

NOTES
- Starts receiving events and servicing them from the client’s runloop(s) using the callback supplied by the client when the stream was created. If a value was supplied for the sinceWhen parameter then “historical” events will be sent via your callback first, then a HistoryDone event, then “contemporary” events will be sent on an ongoing basis (as though you had supplied kFSEventStreamEventIdSinceNow for sinceWhen)
- FSEvents now supports file-level granularity, use kFSEventStreamCreateFlagFileEvents flag when creating events stream to get informed about changes to particular files

VARIABLES
- latency: How often the watcher updates. (This should be set according to use, if you need instant feedback then set it to 0, less frequent then maybe 3.0)
- flags: The flags used to create the watcher
- runLoopMode: The run loop mode for the watcher

## func stop()
	
Stop listening for FSEvents

NOTES
- Stops the stream, ensuring the client’s callback will not be called again for this stream. After stopping the stream, it can be restarted seamlessly via FSEventStreamStart() without missing any events.