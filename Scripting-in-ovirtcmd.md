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

 # Using parse_size

This function is used for parsing string like `4G`, or `16K`. It uses binary prefises, known values are:

    T: 1099511627776 (tera)
    G: 1073741824 (giga)
    M: 1048576 (mega)
    K: 1024 (kilo)
    k: 1024 (kilo)

If given an int value instead of a string, it will return it without modifications.

# Ovcmd context.

The variable `context` contains an oVirtCmd context. The API object can be accessed as context.api. It's already connected, and will be release automatically at the end of the execution, so the user don't need to manage it.

Every noun from the command line is mapped as an accessor. The name of the accessor is the service enumerator, usually called nouns_service, with the '_service' removed. It returns a anonymous accessor, that can be used for `list` or `create` verbs. With `context.accessor.get(name="somename")` or `context.accessor.get(id="976ad5fa-0443-49a7-80f6-68902da4fd9f")`, it return the found object that can be manipulated with binded verbs like `delete` or `export`. It's not the oVirt's object , but an oVirtCmd one. The oVirt's object can be accessed as the `type` property. And the service as as the `service` property.

So the following script:

    print context.macpools
    mac_pool = context.macpools.get(name="Default")
    print mac_pool
    print mac_pool.type
    print mac_pool.service

will output:

    MacPoolsWrapper</macpools>
    MacPoolWrapper</ovirt-engine/api/macpools/0000000d-000d-000d-000d-000000000263>
    <ovirtsdk4.types.MacPool object at 0x33b4a90>
    MacPoolService:/macpools/0000000d-000d-000d-000d-000000000263

