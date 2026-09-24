# Control Flow & Loops

Awake Simple S1 structures conditional execution and repetitive routines using clear block tags.

---

## Conditional Blocks (`if / else`)

Conditionals in Awake Simple S1 must be wrapped in `statement(start)` and `statement(end)` delimiters.

### Syntax:
```text
statement(start)
if variable <var_name> == <value> then
   note: Statements executed when true
else
   note: Statements executed when false
statement(end)
```

### Example:
```text
set variable player_hp = 0

statement(start)
if variable player_hp == 0 then
   play sound "defeat"
   display_error("You fainted!")
   TerminateProcess()
else
   display_success("Still ready for battle.")
statement(end)
```

---

## Repeat Loops

To loop an operation a fixed number of times, use the `repeat` block. The header must conclude with a colon `:`.

### Syntax:
```text
repeat <N> times:
   note: Loop body
finish loop;
```

### Example:
```text
set variable countdown = 5

repeat 5 times:
   display("Detonation in: " + countdown)
   decrease variable countdown by 1
   wait 1 seconds
finish loop;

display_error("BOOM!")
```