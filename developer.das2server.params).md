# DSDF Enhancement Proposal, Structured Parameters

Traditionally the das2 API has been defined by 5 HTTP GET parameters:
1. **server** Service Type
2. **dataset** Dataset selection
3. **start_time** Begin time coordinate to retrieve
4. **stop_time** End time coordinate to retrieve
5. **resolution** Max size of a time bin for server-side averaging
6. **interval** Exact time interval for model based data output
7. **params** A catch-all to pick up anything else

The **params** value was typically passed through a shell injection attack checker and then forwarded on to the reader command line unaltered.  In the case that the shell injection attack check failed, the entire query is rejected.

This is a proposal to optionally structure **params** values and to advertise that structure via the `server=dsdf` API endpoint.

## Proposal
In general, parameter handling is a sophisticated thing, but in order to support 90% or more of existing datasources a general solution is not required.  Most examples of current **params** values fall into three categories.

1. **Flags:** Parameter presence or absences triggers a reader option.
2. **Values:** Parameter passes a value to the reader, typically via an expected string pattern.
3. **Constrained Values:** Parameter passes a value to the reader and there are constraints on the substituted values.

In general lists are handled in DSDF files as follows:
```idl

listname_NN = value
```
Where listname is the name of the list, and NN is a value from 00 to 99.

It is proposed that
1. The listname:
```
param
```
will provide information to clients, via the DSDF endpoint, on the parameter values understood by the data source.

2. Basic parameter values are composed of 4 parts, each separated via a pipe `|` character, since these are not allowed in das2 parameter values and will thus not conflict with value strings.  The general form is:
   
>   *param_name* **|** *description* **|** *substitution_pattern*  **|** *value_constraint*

where all of *description*, *substitution_pattern*, and *value_constraint* are optional.

3. And finally it is proposed that the option DSDF keyword:
   ```
   paramSep
   ```
   be understood by clients to provide the separator string used to denote multiple parameters.
   In instances where `paramSep` is not supplied, the default separator for the HTTP GET 
   parameter `params=` shall be a space, ` ` which is URL encoded as either `+` or `%20` at 
   the client's preference.

## Sections

1. **param_name** - The only required section is the *param_name* which shall not contains spaces
   and must follow the regular expression:
   ```regex
   [a-zA-Z][0-9a-zA-Z_]*
   ```
2. **description** - A human readable description. This may be used by user interface tools
   to provide simple labels for each parameter.  This field may contain any alphanum UTF-8 
   characters as well as spaces and punctuation, excluding a pipe `|`.  This field is optional
   but highly recommended.

3. **substitution_pattern** - The value to transmit if the parameter is used.  If the parameter
   carries a value, the actual value to transmit is represented by the at `@` character.  This 
   field is optional if the **param_name** is the value to transmit. 

4. **value_constraint** - This field consists of two sub-sections:
   > *constraint_type* **:** *constraint values*
   There are two recognized constraint types:
   * **set:** - Provides a set of whitespace separated values that may be transmitted as the value.
 
   * **range:** - Provides a continuous range of floating point values that are valid.  The ranges
     of values are express in the form: 
     ```minimum to maximum
     ```
     where the word `to` is a literal and minimum and maximum provide the minimum and maximum values
     of a 1-dimensional range.
   This field is optional.

## Transmitting multiple parameters
Typically more then one parameter is transmitted to the server.  In this case, some field separator
is needed 

## Examples

```idl
param_00 = 'Bx'                                        ; Case 1, without description
param_00 = 'Bx | Output only search coil X axis data'  ; Case 1 with description

param_01 = 'fft_len | Time points in each DFT | --dftlen @' ; Case 2
param_01 = 'fft_len | | --dftlen @'                         ; Case 2, without description

param_02 = 'fft_len | Time points in each DFT | --dftlen @ | range: 128 to 6144'  ; Case 3 range

param_00 = 'sensor | Output WBR data for sensor | @ | set: Bx By Bz Ex Eu Ev Ew'  ; Case 3 enumeration
```
From the above, it follows that case 1 is just case 3 with an implied substitution pattern of `@` and an implied constraint of `set: Bx`

## Relationship to GUI controls

GUI controls naturally suggest themselves for the set above, but for completeness they are.
* Flags: A reasonable GUI control would be a checkbox, one for each param
* Values: A reasonable GUI control would be a text entry field
* Values Constrained, set: A reasonable GUI control would be a drop list
* Values Constrained, range: A reasonable GUI control would be a par of text entry fields.



