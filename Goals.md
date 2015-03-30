# Project goals

Research questions:
* Are multi-threaded object-oriented programs with a variety of synchronization patterns,
indirect data access, polymorphism, and unstructured parallelism amenable to an efficient
static detection of synchronization defects?
* What is the precision of the static detection in terms of underreporting and overreporting?

Also we have to find out which of programming patterns(in terms of using different types of syncronisation like mutexes, semaphores or happened-before relations) can't be effectively analyzed by static analyzer.

To reach these goals we have to understand methods of static synchronisation defects detection test them on some program examples, which reflects different programing patterns. 