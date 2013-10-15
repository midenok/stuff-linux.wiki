This draft is for desktop environment file copy UI.
Main features of file copier from traditional file copy are:
* Persistent across boots and network failures: i.e. it continues its job whenever it is possible (like download manager);
* Job queues (like in lftp).
    * Queues can be created by user.
    * Automatic queues are created based on destination media (for 1 queue per media).
    * Each queue can span single or multiple CPUs (this can be changed real-time in UI).
* UI:
    * progress of each Job is shown.
    * Individual progress of each file inside each Job can be switched on.
    * all menus and operations can be done through systray icon.
    * 'cancel all' and 'cancel with deletion' commands.
    * seamless integration with desktop environment.
    * maybe integration with some filemanagers (by command 'move job to system').
    * CLI interface: you can operate all things like from systray + attach to each job and see rsync output.