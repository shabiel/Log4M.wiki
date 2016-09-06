# Log4M Manual

## Editorial Note
To get started quickly, read the README.md at the root of the repository.

## Introduction
Developers will frequently add code into programs during development to be able
to identify the path taken during processing, or values which exist at certain
points during processing.  These are generally either written to the console
for interactive programs or to a global location for subsequent analysis.
Since it would be distracting to users or take up unnecessary space during
production usage, this code is then (hopefully) removed prior to release.

The ability to generate mechanisms for leaving logging commands in production
code with the ability to easily activate it if necessary has been demonstrated
with Log4J, etc.  The logging structure within patch XT*7.3*81 was initially
built on the specifications of Log4J using either configuration files or
configuration files located in user specified global locations, but it was
realized that in M it would be more convenient to store all related data in a
single location as an entry in the LOG4M CONFIG file (#8992.7), and to provide
some simple alternatives to the more complex Log4J configuration
specifications.

It was also realized that one of the biggest problems with turning on logging
in production code that is heavily used is the potentially large amount of
information collected for storage.  To alleviate this, the ability to specify
logging only for specific users and/or specific routines was added as well.

One of the major concerns with leaving logging code in production code is the
amount of overhead involved in processing if logging is not active.  In the
case of Log4M, a logging reference involves a call to an entry point in the
XTMLOG routine, followed by a check for the existence of a local variable
associated with active logging.  If the local variable does not exist, control
is returned to the original calling location, resulting in minimal impact if
logging is not activated.

Log4M, like Log4J, supports different levels of logging, ranging from the
highest level, FATAL, through ERROR, WARN, INFO, down to the lowest level,
DEBUG.  If a given level, e.g., WARN, is selected, then logging calls with that
level and those above it (e.g., FATAL and ERROR) are activated.  Usually, there
would be more logging instances present at lower levels and more information.

## The `LOG4M CONFIG` file
The NAME field (#.01) is used to identify the logging to be used.  This should
be a unique name which is used within the source code to activate and terminate
the logging if present in the LOG4M CONFIG file and if the ACTIVE field is set
to a YES value.  For the entry name DUMMYNAME logging would be activated by 

```
S VALID=$$FILEINIT^XTMLOG("DUMMYNAME")
```

The value returned by the extrinsic function FILEINIT^XTMLOG is 1 if the call
was successful and 0 if the call failed to initialize logging. As normally that
isn't expected to fail, except if you try to load a Log4J like configuration
file, you can call it with a DO:

```
DO FILEINIT^XTMLOG("DUMMYNAME")
```

Logging can be terminated by

```
D END^XTMLOG("DUMMYNAME")
```

The ACTIVE field (#.02) has a default value of NO.  The value must be changed
to activate logging, usually with ES, EASY CONFIG (also identified as E).  The
value should be NO to change logging parameters.  YES, EASY CONFIG uses a
couple of fields to specifically indicate the logging mode and level desired.

The EZ ENTRY field (#.03) indicates how logging should be recorded and may be
one or more options separated by a semi-colon. This field is required.

 * The letter C indicates logging output to the console device.  
 * The letter G indicates logging output to a global location.  The default
   location for global logging is under the global node ^XTMP("LOGDATA"). A
   different global location can be specified by adding a comma and the desired
   subscript after the G (e.g., G,MYDATA would result in logging output to
   ^XTMP("MYDATA").
 * The letter S,client-dns-name or ip-address:port indicates a socket
   connection for the data stream which can be viewed by opening a listening
   socket at the client machine. This can be by using netcat, for example.

For example the value  C;G,MYDATA  would result in the output going to the
console device and also stored under the ^XTMP("MYDATA") global.

The EZ LEVEL field (#.04) indicates the level of logging desired and is one of
FAIL, ERROR, WARN, INFO, or DEBUG.  Logging will include the level selected and
all levels above it where FAIL is highest and DEBUG is lowest priority.  This
field is required.

The ROUTINE FILTER field (#.05) may be a null string, or may contain a
comma-separated list of routines for which logging will be turned on.  If one
or more routines are specified, logging statements from other routines not
listed will be ignored.

The USER FILTER field (#.06) may be a null string, or may contain a
comma-separated list of internal entry numbers for the NEW PERSON file (#200)
or DUZ numbers representing the specific users for which logging will be turned
on.  Use of this field is highly recommended for applications which are in
heavy use, especially if logging is to be done at the INFO or DEBUG level.

The following fields are available, but generally will not be used.

The OUTPUT ON CLOSE field (#.07) has a default of (N) None, but can be used to
specify transmission of the logging output to a PRINTER (P) or a MAIL MESSAGE
(M).  If either of these options is selected, the information related to the
output is specified in the OUTPUT SPECS field (#.08).  If a MAIL MESSAGE is
indicated, and nothing entered in the OUTPUT SPECS field, then the mail message
will be sent to the current user.

The OUTPUT SPECS field (#.08) is used to indicate the desired printer
specifications (as would be done to setup for tasking a job) or the desired
mail recipient for the mail message if either has been indicated in the OUTPUT
ON CLOSE field (#.07).  This value is limited to a maximum of 25 characters.
If not specified and a mail message is indicated in the OUTPUT ON CLOSE field
(#.07), the mail message will be sent to the current user. 

The DETAILED CONFIG field (#1) is a word processing field used only if the
ACTIVE field (#.02) is set to YES, DETAILED CONFIG.  The text of the field
would be entered as a configuration file for Log4J and would be used to set the
configuration for logging.

The PRINT LAYOUT field (#2.01) can be used to create a custom logging output
format of up to 245 characters.  The default format is 

```
%d %-5p %L %F - %m%n 
```

where %d is the date/time, %-5p is the priority (p) left justified (-) in a
minimum of 5 spaces, %L is the line within the routine, %F is the routine, %m
is the message associated with the log entry, and %n is the line terminator
(line-feed) which results in the output:

```
%d                   %-5p      %L            %F                    %m
20090218.103417 DEBUG LINE+3 ZZROUTINE – log output text
```

In addition to those used in the default format, %c would indicate category
(this would be specified only in the DETAILED CONFIG), %t would display the job
number, and %M would indicate the current TAG within the routine (i.e., LINE in
the sample above).


