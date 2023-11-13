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

## Examples

```idl
param_00 = 'Bx'                                        ; Case 1, without description
param_00 = 'Bx | Output only search coil X axis data'  ; Case 1 with description

param_01 = 'fft_len | Time points in each DFT | --dftlen @' ; Case 2
param_01 = 'fft_len | | --dftlen @'                         ; Case 2, without description

param_02 = 'fft_len | Time points in each DFT | --dftlen @ | range: 128 to 6144'  ; Case 3 range

param_00 = 'sensor | Output WBR data for sensor | @ | set: Bx By Bz Ex Eu Ev Ew' ; Case 3 enumeration
```
From the above, it follows that case 1 is just case 3 with an implied substitution pattern of `@` and an implied constraint of `set: Bx`

In the simple patterns above `@` is where you poke in the value. Of course regex is the way to go for programmer interfaces, but since DSDFs are for less technical users, avoiding regex seems a fit better to me.

In general I'd avoid typing data, most non-programmers don't really distinguish between data types and data values.  For the *value_constraints* I'd vote that ranges are always floats (that the server may truncate to integers), and sets are always strings.