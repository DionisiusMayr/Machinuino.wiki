# Lexical Rules

`WS` is a whitespace character (spaces, tab, new lines and carriage returns);

    WS              : (' ' | '\t' | '\r' | '\n') -> skip;

`LETTER` is an alphabetic character (uppercase or lowercase);

    fragment
    LETTER          : ('a' .. 'z')
                    | ('A' .. 'Z');

`DIGIT` is a single digit (from 0 to 9);

    fragment
    DIGIT           : ('0' .. '9');


`NAME` is a string of alphanumeric characters (`LETTER` or `DIGIT`) that start with a letter and has at least 2 characters;

    NAME            : LETTER (LETTER | DIGIT)+;

`NUMBER` is a string of one or more `DIGIT`.

    NUMBER          : DIGIT+;

`COMMENT` is anything surrounded by `/*` and `*/`.
 
    COMMENT         : '/*' (.)*? '*/' -> skip;


Comments are completely ignored in this language, and so are whitespaces after generating the tokens.

# Syntactic Rules

* Every block of the `.moore` files is delimited by braces;
* Every list is comma-delimited and the last element of the list must not have a comma after it;
* There can be empty sections (this will generate a warning, though);
* There are 8 reserved words that shouldn't be used as a `NAME`:  'moore', 'states', 'input', 'pins', 'clock', 'transition', 'output' and 'function'.
* `extName` is an optional exclamation mark followed by a `NAME`, where the `NAME` refers to a pin;

# Grammar
The `.moore` files should always start with the word `moore` followed by the `NAME` of the Moore Machine.
This `NAME` does not have any impact in the generated code and should be used only for documentation purposes.

    moore           : 'moore' NAME '{' states input output '}' EOF;

Next there should be three big sections, in order: `states`, `input` and `output`.

The `states` section starts with with the keyword `states`, followed by a block containing a list of `NAME` representing the states.

    states          : 'states' '{' (NAME (',' NAME)*)? '}';

The `input` section is composed by the word `input` followed by a block containing two subsections: the `pins` and `transition`.
    
    input           : 'input' '{' pinsInput transition '}';

The `pins` section is block with a list of pairs (`NAME` : `NUMBER`).
It is mandatory that the lists starts with the `clock` pin, that is used to control when the transitions occurs.

    pinsInput       : 'pins' '{' 'clock' ':' NUMBER (',' NAME ':' NUMBER)* '}';

The `transition` section starts with the word `transtion` and defines what is the required input in order to transition from a state to another.
It starts specifying the current state, followed by a block containing a list of logical expressions and an arrow pointing to the target state. 
The logical expression is composed by conjunction of `extName`.

    transition      : 'transition' '{' (NAME '{' transBlock '}')* '}';
    transBlock      : (partialTrans (',' partialTrans)*)?;
    partialTrans    : logicExp '->' NAME;
    logicExp        : extName ('&' extName)*;

The `output` section is composed by the word `output` followed by a block containing two subsections: the `pins` and `function`.      

    output          : 'output' '{' pinsOutput function '}';

The `pins` section is block with a list of pairs (`NAME` : `NUMBER`).
(Note that it does not required the `clock` pin and every name and number of the pins here must be different from the input pins).

    pinsOutput      : 'pins' '{' (NAME ':' NUMBER (',' NAME ':' NUMBER)*)? '}';

The `function` section starts with the keyword `function` followed by a block defining the output of each state.
The definition starts with the `NAME` of the state followed by a block containing a list of `extName` of the output pins.

    function        : 'function' '{' (NAME '{' funcBlock '}')* '}';
    funcBlock       : (extName (',' extName)*)?;

# Example of a valid `.moore` file:

    moore M1 {
        /* The first state is also the initial state */
        states {
            q0, q1, q2
        }

        input {
            /* The number is the pin number, and the name is the variable label in the target code */
            pins {
                clock:  10,     /* There must be a clock pin to control the readings */
                button: 11,
                switch: 12
            }

            /* The outer "q0" is the current state, the boolean expression is the symbol of the language and the state after the arrow is the next state. */
            transition {
                q0 {
                    button  & switch  -> q1,
                    button  & !switch -> q0,
                    !button & switch  -> q2,
                    !button & !switch -> q1
                }

                q1 {
                    button  & switch  -> q0,
                    button  & !switch -> q0,
                    !button & switch  -> q0,
                    !button & !switch -> q2
                }

                q2 {
                    button  & switch  -> q1,
                    button  & !switch -> q1,
                    !button & switch  -> q2,
                    !button & !switch -> q2
                }
            }
        }
        
        output {
            pins {
                motor: 5,
                led:   6
            }
            
            /* Dictates the output of each state. */
            function {
                q0 {
                    motor,
                    !led
                }

                q1 {
                    !motor,
                    !led
                }

                q2 {
                    motor,
                    led
                }
            }
        }
    }
