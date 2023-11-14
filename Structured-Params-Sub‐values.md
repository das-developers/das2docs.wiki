*A DSDF Enhancement Proposal: Structured Parameters*

## Context

Traditionally the das2 API has been defined by 7 HTTP GET parameters:

1. **server** Service Type
2. **dataset** Dataset selection
3. **start_time** Begin time coordinate to retrieve
4. **stop_time** End time coordinate to retrieve
5. **resolution** Max size of a time bin for server-side averaging
6. **interval** Exact time interval for model based data output
7. **params** A catch-all to pick up anything else

All HTTP GET pairs listed above have well defined values, except
for **params**, which has served as a way to pass almost[1] arbitrary strings
to readers.  Traditionally most readers have not supported nor required extra
configuration data, though as readers become more sophisticated, a simple 
"fill in the blank" style parameters field in das2 client programs such as
Autoplot can prove daunting to end users.  In order to alleviate
this problem, clients need to be able provide common GUI's controls for the
sub-values of the **params** keyword.  This proposal provides a simple structure
for DSDF authors and das2 client programs to communicate the formation of 
such GUIs and to transmit user selections back to a server.

*[1\] das2 servers still check values to guard against shell injection attacks,
other then these checks values are passed through to readers unaltered.*

## Proposal
In general, parameter value handling is a sophisticated thing, and would required
a much more extensive value definition paradigm than the one proposed
here.  Fortunately, for current server deployments the vast majority of sub-values
fall into three categories.

1. **Flags:** Sub-value presence or absences triggers a reader option.

2. **Values:** Sub-value passes a user-value to the reader, typically via
   an expected string pattern.

3. **Constrained Values:** Sub-value passes a user-value to the reader
   and there are constraints on the user-value.

This proposal covers only the three cases above, and for constrained
sub-values, only common constraints are considered.  

The new definitions for supporting structured **params** sub-values are:

1. The sub-value definitions are provide in the DSDF query, aka:
   ```
   ?server=dsdf&dataset=DATASET
   ```
   response as defined in section 2.3 of the [das2.2.2-ICD](https://github.com/das-developers/das2docs/blob/master/das2.2.2-ICD/das2.2.2-ICD.pdf).  In the DSDF query response they are identified
  via the keyword **param**, which may be a list keyword if more then one sub-value is
  defined.
   ```xml
   [00]NNNNNN<server>
     <properties 
       ...
       param_00="section1 | section2 | section3 | section4"
       param_01="section1 | section2 | section3 | section4"
       ...
     />
   </server>
   ```
   Here the keyword *param* follows the DSDF tradition of becoming a list 
   if the keyword is followed by an underscore `_` and a 2-digit integer
   in the range 00 to 09.

2. Since sub-values must be combined into a single value when transmitted
   in an HTTP GET query, a field separator is needed.  Traditionally this
   has been any  whitespace character.  However the DSDF response keyword:
   ```xml
   paramSep="value_separator_string"
   ```
   may be used to specify an alternate string.

3. Sub-value definitions in a DSDF response are composed of 4 parts,
   each separated via a pipe `|` character.  Since pipes are not allowed in
   reader command line values, this separator character will not conflict
   with legal value strings.  The general form is:
   ```
   param_name | description | substitution_pattern | value_constraint
   ```

   where all of *description*, *substitution_pattern*, and *value_constraint* are optional.

## Sub-value definition sections

The sections of a sub-value definition are expanded below.

1. **param_name** - The only required section is the *param_name* which shall
   not contain spaces and must consist of the characters:
   * a-z
   * A-Z
   * All integers
   * The characters: `.`, `_`, `-`, `+`, `:`

2. **description** - A human readable label for user interfaces.  This field
   may contain most any alpha-numeric, or symbol UTF-8 characters as well as
   spaces and punctuation, but not a pipe `|`.  Use of this field is optional
   but highly recommended.  Two pipe characters `| |` with no intervening
   non-white-space text may be used to skip the description, though this
   is not recommended.

3. **substitution_pattern** - The text to transmit if the sub-value is used.
   If response carries user supplied value, the actual value to transmit is
   represented by the at `@` character.  This field is optional.  If not 
   provided, the **param_name** is transmitted as the sub-value.

4. **value_constraint** - This optional field consists of two sub-sections:
   > *constraint_type* **:** *constraint values*

   There are three recognized constraint types:

   * **option:** - Provides a set of white-space separated values any *one* of which
     may be transmitted as the value.

   * **set:** - Provides a set of white-space separated values *any or all* of which my
     my transmitted as the value.  The *first* element of the set is the flag separator
     itself.  The flag separator can not be a space, and must not conflict with the
     value of the `paramSep` keyword in the DSDF response.

   * **range:** - Provides a continuous range of floating point values in the form: 
     ```
     minimum to maximum
     ```
     where the word `to` is a literal and minimum and maximum provide the minimum
     and maximum values of a 1-dimensional range.

## DSDF examples

Most data sources are defined by a simple file called a DSDF (DataSource/DataSet 
Description Format).  DSDFs follow a limited set of the IDL language syntax,
including it's line-continuation syntax.  The following examples demonstrate
sub-value definitions in a DSDF file.

```idl
param_00 = 'Bx'                                        ; Boolean flag
param_00 = 'Bx | Output only search coil X axis data'  ; Boolean flag with description

param_01 = 'fft_len | Time points in each DFT | --dftlen @'    ; User value without constraints
param_01 = 'fft_len | | --dftlen @'                            ; Same, but no label
param_01 = 'fft_len | Time points in each DFT | --dftlen @ '+$ ; now with a constraint
           '| range: 128 to 6144'  

param_02 = 'sensor | Output WBR data for sensor | @ '+$   ; Set of flags, with 
           '| set: , Bx By Bz Ex Eu Ev Ew'                ; sub-sub separator

paramSep = ';'
```

## Transmission examples

In order to fit into the existing das2 API, all sub-values must be transmitted together
as the value of the HTTP GET parameter: `params`.  To relate sub-value definitions to
`params=` values, translation examples are provided here.

Assuming a set of sub-values defined by these DSDF entries:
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
example translations follow.

1. Example: Drop data collected after an attenuator setting change.
```
params=attn_filter
```
2. Example: Specifying a 1/2 overlap PSD for the Bx and By sensors
```
params=slide2;Bx,By
```
3. Example: Specify that DFT's are length 6144 and that we want a Hann window and a median of 3 filter
```
params=--dftlen+6144;--window+hann;--median+3
```

## Relationship to GUI controls

GUI controls naturally suggest themselves for the cases covered here, but for
completeness a reasonable set is suggested below.  These are only suggestions
as clients know best the needs of their intended audience.

* **Flag Params:** A checkbox
* **Value Params:** A text entry field
* **Constrained Value Params, option:** A drop list with 'none' as one of the entries.
* **Constrained Value Params, set:** Multiple check boxes, one for each value.
* **Constrained Value Params, range:** A pair of text entry fields

According the das2 ICDs, the `params=` HTTP GET parameter is not required. That
continues to be the case.  Thus all GUI controls would start with empty 
values and must be returnable to empty values even after some value is selected.

## Error handling

In cases where a `param_XX` definition does not comply with this specification,
client programs should not attempt to create a complex GUI for erroneous
sub-value definitions.  Instead the following will suffice: 

1. a text display of the sub-value definition from the DSDF provided as a label
2. some indication the sub-value is not well defined
3. a text box so that a sub-value may still be entered

When the dataset query is issued, a white-space stripped version of the text from
the box should be transmitted to the server as a sub-value.  Only this text is
transmitted and is not decorated with `param_name=` or any other text.   The
following example demonstrates fall-back sub-value handling.

* The sub-value definition below does not follow this specification because
  the param_name field contains intermediate spaces.
  ```xml
  [00]000088<stream>
    <properties
      ...
      param_00="Toggle the +5 V input line (default off)"
      ...
    />
  </stream>
  ```
* Here's a possible fall-back GUI for this sub-value, assuming the user typed
  a value of `on`:
  ```
   Toggle the +5 V input line (default off)*
   +--------------------------------+
   |on                              |
   +--------------------------------+

   ... other GUI Form controls ...

   *This parameter definition is not well-formed, contact
    <tech.contact@uni.edu> for data source updates.
   ```
* and the following would be transmitted in the `server=dataset` query:
  ```
  params=on
  ```
  which is most likely not correct, and may trigger an email message
  to a technical contact, as it should.

## Limitations and expansions

It is understood that this proposal is a basic definition for constructing 
simple GUI forms and does not address data source APIs in general.  It
is also understood that some parameter lists currently in use in the *das2*
ecosystem can not be defined by this specification.  

Furthermore, like all das2 specifications, this proposal represents a minimal
set of requirements.  Expansions are not restricted.  For example, the use of
additional sub fields in addition the four defined here:
>   *param_name* **|** *description* **|** *substitution_pattern*  **|** *value_constraint*

is permissible, though clients and servers are free to ignore fields beyond
the first four.  

Overall this specification leaves the user *description* field to do a fair bit of
work.  It needs to explain the consequences of various input values and even define
any defaults that exist if the sub-value is not sent to the server at all.  Thus
as an expansion, servers and clients could exchange structured *description* fields
so long as these are also human readable.

Finally other keywords could be defined to carry additional structured sub-value
information, so long as these do not conflict with `param_XX` and `paramSep` as
defined here.