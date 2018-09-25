<b>C++ Guide Series</b>\
[Architecture](MadaraArchitecture) | [Knowledge Base](InteractingWithTheKnowledgeBase) | [Networking](InteractingWithTheTransport) | [Containers](KnowledgeContainers) | [Threads](WorkingWithThreads) | [Optimizations](OptimizingKaRL) | [KaRL](KarlLanguage) | [Encryption](Encryption) | [Checkpointing](Checkpointing) | [Knowledge Performance](KnowledgePerformance) | Logging

----

# Overview

Logging is the process of saving or printing useful information to a console, file, or knowledge base that can be used for later analysis or forensics. Logging is especially useful for debugging problems that occurred during an execution of a MADARA-enabled program. In this wiki, we'll describe how to use `madara::logger::Logger`, the global logger, custom loggers, thread local logging, and also the performance potential of using the KnowledgeBase class itself.

![The types of logging in MADARA](https://imgur.com/LfNtBq1.png)

----

Table of Contents
=================

   * [Overview](#overview)
   * [The Basics of Print-based Logging](#the-basics-of-print-based-logging)
      * [The Functions Available to the Logger](#the-functions-available-to-the-logger)
      * [Logging Levels](#logging-levels)
         * [The MADARA Log Levels](#the-madara-log-levels)
      * [Examples of Print-Based Logging](#examples-of-print-based-logging)
         * [Example of Logging to STDERR](#example-of-logging-to-stderr)
         * [Example of Logging to Files](#example-of-logging-to-files)
         * [Example of Logging with a Prefix](#example-of-logging-with-a-prefix)
         * [Example of Logging Levels](#example-of-logging-levels)
   * []()

----

# The Basics of Print-based Logging

Print-based logging is the process of printing useful text-based messages to a console, system logger, or file. In MADARA logging, there is no STDOUT or std::cout target because MADARA is primarily focused on multi-threaded, multi-agent systems, and STDOUT is a buffered output. Consequently, MADARA text-based logging focuses on STDERR, system loggers, and files through the `madara::logger::Logger` class. The built-in MADARA Logger class works in exactly the same way that the C-style `printf` works.

---

## The Functions Available to the Logger

```c++
void 	add_file (const std::string &filename)
 	Adds a file to the logging output
 
void 	add_syslog (void)
 	Adds the system logger to the logging output (Android, stderr)
 
void 	add_term (void)
 	Adds terminal to logger outputs (On Android, also means syslog)
 
void 	clear (void)
 	Clears all log targets. Useful for removing the default add_term
 
int 	get_level (void)
 	Gets the maximum logging detail level
 
std::string 	get_tag (void)
 	Gets the tag used for syslogs (e.g. Android)
 
void 	log (int level, const char * message,...)
 	Logs a message to all added loggers
 
void 	set_level (int level)
 	Sets the maximum logging detail level
 
void 	set_tag (const std::string &tag)
 	Sets the tag used for syslogs
 
void 	set_timestamp_format (const std::string &format="%x %X: ")
        Sets a prefix to all log messages that can include time information, threading, etc.
```

---

## Logging Levels

When you use a custom logger (an instantiation of `madara::logger::Logger` in your program), you can set any levels you want from 0 to INT_MAX. It is recommended that you make your own logger level enumeration and then use this when you are using the `Logger` class. However, you can also use the logging levels provided in the `madara/logger/Logger.h` file.

The important thing to understand about logging levels is that logging events consists of two levels: 1) the level of the event and 2) the maximum event level that your logger is logging at the moment.

### The MADARA Log Levels
```c++
enum LogLevels
{
  LOG_EMERGENCY = 0,    // emergencies (usually errors that are absolutely necessary) 
  LOG_ALWAYS = 0,       // events that are always logged, no matter the set level
  LOG_ERROR = 1,        // error events (DEFAULT LOG LEVEL)
  LOG_WARNING = 2,      // warning events
  LOG_MAJOR = 3,        // major events such as results of functions/features
  LOG_MINOR = 4,        // minor events within functions/features
  LOG_TRACE = 5,        // trace through functions
  LOG_DETAILED = 6      // extreme detail
```

---

## Examples of Print-Based Logging

---

### Example of Logging to STDERR

With a custom MADARA logger:

**Code**
```c++
#include "madara/logger/Logger.h"

int my_variable = 10;
std::string my_string = "this string";

// by default, loggers print to stderr
madara::logger::Logger logger;
logger.log (madara::logger::LOG_ALWAYS, "My variable is %d. My string is %s\n",
  my_variable, my_string.c_str ());
```

**Console Output**
```c++
My variable is 10. My string is this string
```

---

### Example of Logging to Files

**Code**
```c++
#include "madara/logger/Logger.h"

int my_variable = 10;
std::string my_string = "this string";
std::string my_file_name = "logger_output.txt";

// by adding file, we print to both stderr and the file. To only print to file,
// we would need to call clear() before calling add_file(my_file_name)
madara::logger::Logger logger;
logger.add_file (my_file_name);

logger.log (madara::logger::LOG_ALWAYS, "My variable is %d. My string is %s\n",
  my_variable, my_string.c_str ());
```

**Console Output**
```c++
My variable is 10. My string is this string
```

**Contents of logger_output.txt**
```c++
My variable is 10. My string is this string
```

---

### Example of Logging with a Prefix

**Code**
```c++
#include "madara/logger/Logger.h"

int my_variable = 10;
std::string my_string = "this string";
std::string my_file_name = "logger_output.txt";

// set_timestamp_format supports anything in strftime and also a few custom symbols:
// %MGT: get current time in seconds.nanoseconds
// %MTN: get thread name (discussed more later in thread local)
// %MTZ: get thread hertz (discussed more later in thread local)
madara::logger::Logger logger;
logger.set_timestamp_format ("%x %X: MyProgram: ");

logger.log (madara::logger::LOG_ALWAYS, "My variable is %d. My string is %s",
  my_variable, my_string.c_str ());
```

**Console Output**
```c++
09/24/18 12:00:05: MyProgram: My variable is 10. My string is this string
```

---

### Example of Logging Levels

**Code**
```c++
#include "madara/logger/Logger.h"

madara::logger::Logger logger;
logger.set_level (madara::logger::LOG_MAJOR);

logger.log (madara::logger::LOG_ALWAYS, "This message is LOG_ALWAYS (0)\n");
logger.log (madara::logger::LOG_ERROR, "This message is an error at LOG_ERROR (1)\n");
logger.log (madara::logger::LOG_WARNING, "This message is LOG_WARNING (2)\n");
logger.log (madara::logger::LOG_MAJOR, "This message is LOG_MAJOR (3)\n");
logger.log (madara::logger::LOG_MINOR, "This message is LOG_MINOR (4)\n");
logger.log (madara::logger::LOG_TRACE, "This message is LOG_TRACE (5)\n");
logger.log (madara::logger::LOG_DETAILED, "This message is LOG_DETAILED (6)\n");
```

**Console Output**
```c++
This message is LOG_ALWAYS (0)
This message is an error at LOG_ERROR (1)
This message is LOG_WARNING (2)
This message is LOG_MAJOR (3)
```
