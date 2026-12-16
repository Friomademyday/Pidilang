## ABOUT PIDILANG

PidiLang is not a prototype. It is a blueprint that already runs.

It is a programming language written in Nigerian Pidgin so you code the way you talk. No semicolons, no strange syntax. If you can speak Pidgin, you can write PidiLang.

This repo contains the working language:

- `pidi_engine.py` the interpreter that runs `.pidi` files
- `lexicon.py` the full engine with variables, input, conditionals, and math
- `myscript.pidi` an example program
- `index.html` the browser playground that runs PidiLang without installing anything

### HOW IT WORKS

You write Pidgin. The engine tokenizes it, reads the keywords, and executes it.

    DAT_ME power = 10
    DAT_ME boost = 5
    DAT_ME total = power JOIN_AM boost
    TALK_AM "Pidi Engine Level:"
    TALK_AM total
    FINISH

That is real code. It stores variables, adds them, prints them, and exits.

### THE LANGUAGE

- DAT_ME: create a variable
- TALK_AM: print / say something
- ASK_AM: ask the user for input
- SUPPOSE / IF_E_BAD: conditionals
- TRY_YOUR_BEST: try block
- JOIN_AM / MINUS_AM / TIMES_AM / SHARE_AM: add, subtract, multiply, divide
- E_BE_SAME / NO_BE_SAME / PASS_AM / UNDER_AM: ==, !=, >, <
- FINISH: end the program

Errors speak Pidgin too: MUMU_ERROR, INVALID_LEXICON, "I no sabi wetin be..."

### WHY IT EXISTS

Programming should not require you to think in English first. PidiLang proves a language can be built on Pidgin logic, Pidgin grammar, and Pidgin humour and still be a real, runnable language.

This is the foundation.
