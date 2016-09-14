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

## Logging without using the `LOG4M CONFIG` file
If you plan to deploy your logging code in production, you should always use
the `LOG4M CONFIG` file. However, if you wish to take advantage of logging in a 
very quick way for some debugging while developing, you can turn on logging by
passing specifiers to INITEASY^XTMLOG:

```
D INITEASY^XTMLOG(CONFIG,LEVEL,NAME,XTLOGLIN,XTMLROUS,XTMLUSRS)
```

The only required parameter is CONFIG, and you can pass the C, G, or S, as
detailed in the section below. If LEVEL isn't specified, it defaults to DEBUG,
outputting everything. NAME defaults to XTMLOG if not passed in. XTLOGLIN 
(standing for log line) is the caller's line if not passed in. XTMLROUS and
XTMLUSRS are both comma delimited lists for routines and users which would
turn on logging.

A very simple example:

(Note: SAVEARR prints arrays, and works best with sockets.)

```
D INITEASY^XTMLOG("S,127.0.0.1:9882")
D DEBUG^XTMLOG("END OF PROCESSING")
D SAVEARR^XTMLOG($NA(^TMP("XUDEVICE")))
D ENDLOG^XTMLOG()
```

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
%d              %-5p  %L     %F        - %m             %n
20090218.103417 DEBUG LINE+3 ZZROUTINE – log output text\n
```

In addition to those used in the default format, %c would indicate category
(this would be specified only in the DETAILED CONFIG), %t would display the job
number, and %m would indicate the current TAG within the routine (i.e., LINE in
the sample above).

## Adding Logging to Source Code
For the following discussion on logging, it will be assumed that an entry has
been created with the NAME value of TEST_ENTRY, the EZ ENTRY value of C;G and
the EZ LEVEL value of DEBUG.

As indicated earlier, initiation of logging uses the FILEINIT entry in XTMLOG
specifying the name of the LOG4M CONFIG file entry to be used.

```
S VALID=$$FILEINIT^XTMLOG("TEST_ENTRY")
```

The value returned is 1 if initiation of logging was successful and 0 if
logging was not started. You can also start it with a DO rather an extrinsic
function.

And to terminate logging, the ENDLOG entry in XTMLOG is used, again specifying
the name of the LOG4M CONFIG file entry used.

```
D ENDLOG^XTMLOG("TEST_ENTRY")
```

This call can be made safely without regard to whether initiation of logging
was successful or not (If it wasn’t successful, there would be nothing for it
to terminate). 

Actual logging is done by using the entry in XTMLOG which matches the priority
to be associated with the log entry (FAIL, ERROR, WARN, INFO, or DEBUG) and at
least one argument, the text for the log entry, is required.

```
D FAIL^XTMLOG("Didn’t work here")
```

Since it is often desirable to include the value for a variable, instead of
requiring the entry of code such as...

```
D ERROR^XTMLOG("Got here by mistake: VARIABLE="_VARIABLE)
```

... a second, optional, argument was added which can be one or more comma-separated
variable names to be displayed along with the values for the variable(s).  The
code

```
D WARN^XTMLOG("Got here by mistake","VARIABLE")
```

results in the output message being displayed as [the output displayed here
shows only the message part and does not include the first part of the default
output shown above, date-time, priority, line and routine information]

```
Got here by mistake – VARIABLE: value_of_variable
```

As mentioned, multiple variables may be entered together in the second
argument, separated by commas

```
D INFO^XTMLOG("Entered tag","VAR1,VAR2,VAR3")
```

Results in the output being displayed (with VAR2 undefined) as

```
Entered tag – VAR1: value_of_var1
Entered tag – VAR2: <undefined>
Entered tag – VAR3: value_of_var3
```

There are times, however, when the variable may be an array, and its values are
desired as well.  This takes a third, optional, argument.  A value of 1
indicates that arrays, if present, should be expanded.

```
D DEBUG^XTMLOG("Analysis complete","VAR1,VAR2,VAR3(4)",1)
```

```
Analysis complete – VAR1: value_of_var1
Analysis complete – VAR2: value_of_var2
Analysis complete – VAR2(1): value_of_var2(1)
Analysis complete – VAR2(1,1): value_of_var2(1,1)
Analysis complete – VAR3(4): <undefined>
Analysis complete – VAR3(4,0): value_of_var3(4,0)
Analysis complete – VAR3(4,1): value_of_var3(4,1)
```
This can be extended to closed global references as well

```
D DEBUG^XTMLOG("Lots of data","VAR1,"_$NA(^TMP($J,"XX")),1)
```

Resulting in output similar to

```
Lots of data – VAR1: value_of_var1
Lots of data – ^TMP($J,"XX"): <undefined>
Lots of data – ^TMP($J,"XX",1,0): value1
Lots of data – ^TMP($J,"XX",1,1): value2
Lots of data – ^TMP($J,"XX",2,0): value3
```

Currently, the expanded format does not work in streaming to
a socket. For that, you have to use SAVEARR^XTMLOG:

```
D SAVEARR^XTMLOG($NA(^TMP($J,"XX")))
```

Resulting in output similar to

```
^TMP($J,"XX"): <undefined>
^TMP($J,"XX",1,0): value1
^TMP($J,"XX",1,1): value2
^TMP($J,"XX",2,0): value3
```

With one to three arguments, a log entry can be created with the data necessary
to provide an understanding of the location and critical values in the process.

## Global Storage Format
Data stored in a global location is stored in the ^XTMP global with subscripts:

 1.	the first subscript being the text specified (e.g., G,MYSTUFF using the subscript "MYSTUFF") or the default subscript "LOGDATA"; 
 2.	The second subscript is the user’s DUZ value (internal entry number in file 200);
 3.	the third subscript is the date-time the logging started in yymmdd.hhmmss format; 
 4.	the fourth subscript is the job number ($JOB);
 5.	the fifth subscript is the current date-time in the same format; 
 6.	the sixth subscript is a count of the number of separate times logging has been called; 
 7.	the seventh subscript is the TAG^ROUTINE from which the logging call is made; and  
 8.	the eighth subscript is a line count within the current logging call (for multiple variables, etc.). 

```
 ^XTMP("LOGDATA",20,"090218.111534",5400446,"090218.111534",8,"TAG+9^ZZROU",1)
```

The lifetime of the logged data associated with the first subscript of the
global reference [e.g., the default ^XTMP("LOGDATA")] is set at or extended to
one week from the most recent start of a logging process.

The data associated with the global node is in the default format shown earlier
(date-time, priority, line, routine, and text for the log entry).

## Viewing Log Data
Log data sent to the console or to a socket can't be viewd again; however,
data stored in ^XTMP can. The entry point VIEW/DISPALY/VIEWLOG/LOGVIEW^XTMLOG
(all entry points are synonyms) will let you view logged data. Here's an 
example of how to use it.

```
VX13>D VIEW^XTMLOG

Select LOG4M CONFIG NAME: ?
    Answer with LOG4M CONFIG NAME
   Choose from:
   XTMLT1
   ZZUTXTL1

Select LOG4M CONFIG NAME: XTMLT1
Select NEW PERSON NAME: ?
 Answer with NEW PERSON NAME, or INITIAL, or SSN, or VERIFY CODE, or
     NICK NAME, or SERVICE/SECTION, or DEA#, or VA#, or IDENTIFIER, or
     ALIAS, or NPI
 Do you want the entire NEW PERSON List? Y  (Yes)
   Choose from:
   HABIEL,SAM        SMH          PHARMACIST

Select NEW PERSON NAME: HABIEL,SAM       SMH          PHARMACIST
Select Log Date: ?
 Answer with Log Date NUMBER, or NAME
 Do you want the entire 11-Entry Log Date List? Y  (Yes)
   Choose from:
   1            3160913.153957                    $J: 28300
   2            3160913.153958                    $J: 28300
   3            3160913.153959                    $J: 28300
   4            3160913.154                       $J: 28300
   5            3160913.154001                    $J: 28300
   6            3160913.154002                    $J: 28300
   7            3160913.154003                    $J: 28300
   8            3160913.154004                    $J: 28300
   9            3160913.154005                    $J: 28300
   10           3160913.154006                    $J: 28300
   11           3160913.154007                    $J: 28300

Select Log Date: 3160913.154
     1   3160913.154                              $J: 28300
     2   3160913.154001                           $J: 28300
     3   3160913.154002                           $J: 28300
     4   3160913.154003                           $J: 28300
     5   3160913.154004                           $J: 28300
Press <RETURN> to see more, '^' to exit this list, OR
CHOOSE 1-5: 2  9-13-2016@15:40:01                 $J: 28300
                           ---- JOB NUMBER 28300 ----

20160913.154001: INFO  TESTS+1 XTMLT1 - ENTERED TESTS

================================================================================

20160913.154001: DEBUG TESTS+2 XTMLT1 - TEST1 - DUZ: 118

================================================================================

20160913.154001: DEBUG TESTS+3 XTMLT1 - TEST2 - DUZ: 118
20160913.154001: DEBUG TESTS+3 XTMLT1 - TEST2 - DUZ(0): #
20160913.154001: DEBUG TESTS+3 XTMLT1 - TEST2 - DUZ(1):
20160913.154001: DEBUG TESTS+3 XTMLT1 - TEST2 - DUZ(2): 1
20160913.154001: DEBUG TESTS+3 XTMLT1 - TEST2 - DUZ("AG"): O
20160913.154001: DEBUG TESTS+3 XTMLT1 - TEST2 - DUZ("BUF"): 1
20160913.154001: DEBUG TESTS+3 XTMLT1 - TEST2 - DUZ("LANG"): 1

================================================================================

20160913.154001: DEBUG TESTS+9 XTMLT1 - TEST3 - ^TMP(28300,"VALUE"): VALUE

================================================================================

20160913.154001: DEBUG TESTS+10 XTMLT1 - TEST4 - DUZ: 118
20160913.154001: DEBUG TESTS+10 XTMLT1 - TEST4 - ^TMP(28300,"VALUE"): VALUE

================================================================================

20160913.154001: DEBUG TESTS+11 XTMLT1 - TEST5 - ^TMP(28300): <undefined>
20160913.154001: DEBUG TESTS+11 XTMLT1 - TEST5 - ^TMP(28300,"VALUE"): VALUE
20160913.154001: DEBUG TESTS+11 XTMLT1 - TEST5 - ^TMP(28300,"VALUE1"): VALUE1
20160913.154001: DEBUG TESTS+11 XTMLT1 - TEST5 - ^TMP(28300,"VALUE1",1): VALUE1,1
20160913.154001: DEBUG TESTS+11 XTMLT1 - TEST5 - ^TMP(28300,"VALUE2"): VALUE2

================================================================================

20160913.154001: INFO  TESTS1+1 XTMLT2 - ENTERED TESTS1

================================================================================

20160913.154001: DEBUG TESTS1+2 XTMLT2 - VARIABLE - XX: 10

================================================================================

20160913.154001: INFO  TESTS+13 XTMLT1 - EXITING TESTS

================================================================================
```

In your terminal, your output will be colorized as follows:
 
 * Dates and Job Information are in Bold White
 * Debug data is in Green.
 * Divider Lines are in Red

Once you are done with viewing the logs and no longer need them, you can 
delete them by `D CLEAR^XTMLOG`

```
VX13>D CLEAR^XTMLOG

Select LOG4M CONFIG NAME: ?
    Answer with LOG4M CONFIG NAME
   Choose from:
   XTMLT1
   ZZUTXTL1

Select LOG4M CONFIG NAME: XTMLT1
```
