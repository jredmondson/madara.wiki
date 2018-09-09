<b>C++ Guide Series</b>\
[Architecture](MadaraArchitecture) | [Knowledge Base](InteractingWithTheKnowledgeBase) | [Networking](InteractingWithTheTransport) | [Containers](KnowledgeContainers) | [Threads](WorkingWithThreads) | [Optimizations](OptimizingKaRL) | [KaRL](KarlLanguage) | [Encryption](Encryption) | [Checkpointing](Checkpointing) | [Knowledge Performance](KnowledgePerformance) | Logging

----

# Overview

Logging is the process of printing useful information to a console or file that can be used for later analysis or forensics. Logging is especially useful for debugging problems that occurred during an execution of a MADARA-enabled program. In this wiki, we'll describe how to use madara::logger::Logger and some of the helpful features.

----

----

# Logging

----
Table of Contents
=================

   * [Logging Basics](#logging-basics)
   * [1 Input basics and behavior](#1-input-basics-and-behavior)
   * [2.Logging level](#2-logging-level)
   * [3.Timestamp output prefix](#3-timestamp-output-prefix)
   * [4.Thread Local](#4-thread-local)
   * [More Information](#more-information)
      * [Video Tutorials](#video-tutorials)

----

# Logging Basics

# 1. Input basics and behavior
The inputs are an integer for level, and a printf like string along with required parameters defined by the input string. The level is optional, as it can be set via a setter method. However, the logging output can be prefixed with custom printf like keystrings. Further, the input print like string also supports these custom Madara keystrings.
Supporting functional methods define how to work with the logger class.
* clear(void) -- Clears all log targets 

_Example use case of logging in Madara_

~~~~~~ 
#include "madara/logger/GlobalLogger.h"
#include "madara/utility/Utility.h"

namespace logger = madara::logger;
namespace utility = madara::utility;

int main (int, char **)
{
  madara::knowledge::KnowledgeBase knowledge;

  // set our id to 0 and let other threads know that we are ready
  knowledge.print ("Printing to file madara_log_file_only.txt\n");
  logger::global_logger->set_level (logger::LOG_DETAILED);
  logger::global_logger->clear ();
  logger::global_logger->add_file ("test_logging_to_file.txt");


  return 0;
}
~~~~~~ 



----

