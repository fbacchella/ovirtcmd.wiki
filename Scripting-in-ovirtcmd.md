# Presentation

ovirtcmd can evaluate python script, with enhanced ovirt context.

    ./ovcmd eval -h
    Usage: ovcmd [options] script

    Options:
      -h, --help            show this help message and exit
      -v VARIABLE VALUE, --variable=VARIABLES
                            a variable, written as -V name value
      -e ENVIRONMENTS, --environment=ENVIRONMENTS
                            Complementary environment


# Scripting environment

The script will have the following variables defined:

* context: the accessor to ovcmd, it will be detailled later.
* parse_size: a simple help function. It take a string argument, and convert it to a integer, using binary prefix.

Every variable given on the command line will be added as a string.

Complementary environment are yaml files, that must contain a dictionary as a top level. This dictionary will be added as variables, using yaml parsing rules from libyaml.

 Yaml files can also previously defined variables written as ${variable}

For example, given this yaml file `sample.yaml`:

    a: True
    b: 1
    c: 4.5
    d:
        a: 1
        b: 2
    e: ${invar}

Launching the script `output.py`:

    for k, v in globals().items():
        if k == "__builtins__":
            continue
        else:
            print "%s: %s %s" % (k, v, type(v))

with `./ovcmd eval -v invar 1 -e sample.yaml output.py` will output:

    context: <ovlib.context.Context object at 0x2858b50> <class 'ovlib.context.Context'>
    parse_size: <function parse_size at 0x19fe6e0> <type 'function'>
    a: True <type 'bool'>
    b: 1 <type 'int'>
    c: 4.5 <type 'float'>
    d: {'a': 1, 'b': 2} <type 'dict'>
    e: 1 <type 'str'>
    invar: 1 <type 'str'>

  