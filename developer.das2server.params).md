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
   and must consist of only the characters:
   * a-z
   * A-Z
   * All integers
   * The characters: `.`, `_`, `-`

2. **description** - A human readable description. This may be used by user interface tools
   to provide simple labels for each parameter.  This field may contain any alpha-numeric
   UTF-8 characters as well as spaces and punctuation, excluding a pipe `|`.  This field
   is optional but highly recommended.

3. **substitution_pattern** - The value to transmit if the parameter is used.  If the parameter
   carries a value, the actual value to transmit is represented by the at `@` character.  This 
   field is optional if the **param_name** is the value to transmit. 

4. **value_constraint** - This field consists of two sub-sections:
   > *constraint_type* **:** *constraint values*
   There are two recognized constraint types:
   * **option:** - Provides a set of whitespace separated values and *one* of which that
     may be transmitted as the value.
   * **set:** - Provides a set of whitespace separated values any or all of which my
     my transmitted as the value.  The *first* element of the set is the flag separator
     itself. 
   * **range:** - Provides a continuous range of floating point values that are valid.  The ranges
     of values are express in the form: 
     ```
     minimum to maximum
     ```
     where the word `to` is a literal and minimum and maximum provide the minimum and maximum values
     of a 1-dimensional range.
   This field is optional.

## DSDF Examples

The following examples represent specifying these parameters in a DSDF file.

```idl
param_00 = 'Bx'                                        ; Case 1, without description
param_00 = 'Bx | Output only search coil X axis data'  ; Case 1 with description

param_01 = 'fft_len | Time points in each DFT | --dftlen @' ; Case 2
param_01 = 'fft_len | | --dftlen @'                         ; Case 2, without description

param_02 = 'fft_len | Time points in each DFT | --dftlen @ | range: 128 to 6144'  ; Case 3 range

param_00 = 'sensor | Output WBR data for sensor | @ | flags: , Bx By Bz Ex Eu Ev Ew'  ; Case 3 enumeration

paramSep = ';'
```
From the above, it follows that case 1 is just case 3 with an implied substitution pattern of `@` and an implied constraint of `set: Bx`

## Transmission examples

In order to fit into the existing das2 API, all optional parameters must be transmitted as
a value of the single HTTP GET parameter: `params`.  Such complicated values are often 
better understood via examples. 

In the transmission examples below, the parameters are defined by these DSDF entries.
```idl
param_00 = 'sensor | Output WBR data for sensor | @ | set: , Bx By Bz Ex Eu Ev Ew'

param_01 = 'fft_len | Time points in each DFT | --dftlen @ | range: 64 6144'

param_02 = 'slide_denom | Denominator of the slide fraction. '+$
           '2 = slide by 1/2, 4 = slide by 1/4, etc. | slide@ | range: 1 to 8'

param_03 = 'window | Window to apply to the waveforms, if any '+$
           '| --window @ | option: hann edge_cosine'

param_04 = 'median_filter | Take the median value of each set of N '+$
           'points prior to the FFT | --median @ | option: 3 5'

param_05 = 'attn_filter | Drop data points collected immediately after'+$
           ' a pre-amp attenuator range change'

paramSep = ';'
```

1. Drop data collected after an attenuator setting change.
```
params=attn_filter
```
2. Specifying a 1/2 overlap PSD for the Bx and By sensors
```
params=slide2;Bx,By
```
3. Specify that DFT's are length 6144 and that we want a Hann window and a median of 3 filter
```
params=--dftlen+6144;--window+hann;--median+3
```

## Limitations and Expansions

It is understood that this proposal is a basic definition for constructing 
user-interface GUI forms and does not address data source APIs in general.  It
is also understood that some parameter lists currently in use in the *das2*
ecosystem can not be defined by this specification.  

Furthermore, like all das2 specifications, this proposal represents a minimal
set of requirements.  Expansions are not restricted.  For example, the use of
additional sub fields in addition the four defined here:
>   *param_name* **|** *description* **|** *substitution_pattern*  **|** *value_constraint*

is not constrained, though clients and servers are free to ignore fields beyond
the first four.  

Overall this specification leaves the user description field to do a fair bit of
work.  It should explain the consequences of various input values and even define
any defaults that exist if the parameter is not sent to the server at all.  Thus
as an expansion, servers and clients could exchange structured description fields
so long as these are human readable.

Finally other keywords could be defined to carry additional structure parameter
information, so long as a given das2 server and it's intended client understand
the additional information and it does not conflict with this specification.

## Relationship to GUI controls

GUI controls naturally suggest themselves for the set above, but for completeness
a reasonable set is suggested below.  These are only suggestions as clients 
know best their intended audience.

* **Flag Params:** A checkbox
* **Value Params:** A text entry field
* **Constrained Value Params, option:** A radio-button set with 'none' as one of the options.
* **Constrained Value Params, set:** Multiple check boxes, one for each set value.
* **Constrained Value Params, range:** A pair of text entry fields

According the das2 ICDs, the `params=` HTTP GET parameter is not required. That
continues to be the case.  Thus all GUI controls would should start with empty 
values, and none should required user input.
