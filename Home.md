# f90getopt Help 

Content:

* [How to use it in your project](#How-to-use-it-in-your-project)
* [Usage of f90getopt features](#Usage-of-f90getopt-features)
   * [Long options](#Long-options)
   * [Short options](#Short-options)
* [Full working example](#Full-working-example)

## How to use it in your project

It is recommended to add the file `f90getopt.F90` to the source files of your Fortran project and compile them together, e.g. with the GNU Fortran compiler:

```
gfortran f90getopt.F90 myapp.f90 -o myapp
```

You can deploy the file `f90getopt.F90` with your project. These avoids external dependencies and others can compile your project straight away. To use it as a library refer [README.md](https://github.com/haniibrahim/f90getopt/blob/master/README.md), section "Compile and link to (static) library".

## Usage of f90getopt features
 
In your project make use of *f90getopt* by adding `use f90getopt` in the head of your Fortran-file. If you do not want to use long options, as `--alpha` you can go straight to [Short options](#Short-options).

### Long options

When you want to use long option you have to specify the derived type array `option_s`. This function is optional.  If you do not want to use long options at all you can skip this. `option_s` array variable contains 3 values:

| No. | Description       | Type      | Size | Example |
|-----|-------------------|-----------|------|---------|
|  1  | Long option name  | character | 2-80 | "alpha" |
|  2  | Value required    | boolean   |  1   | .true.  |
|  3  | Short option name | character |  1   |   "a"   |

A complete definition of `option_s` could look like:

```
type(option_s) :: opts(1)
opts(1) = option_s("alpha", .true., "a")
```

If the 2nd value is `.true.` the option need a value, e.g. "--alpha=5" or "--alpha 5". The values are stored in the value "optarg". It is a character array of 80 units independently if you commit text or numbers. You may have to convert them (see below).

The array variable's name, here `opts`, is arbitrary. But you have to stuck with the name `option_s`.

### Short options

This is not optional and the **core function of *f90getopt***. If you also want to use long options, you have to specify them with `option_s` [before](#Long-options). Short options are like `-a` or `i 9.3`.

Call the `getopt()` function in a select-case statement and process options one by one. `getopt()` has 2 parameters:

1. Character array of short option characters. These are single characters concatenated together without spaces. If a colon ":" follows a character means that this option requires a value. E.g. `"af:bhi:"` contains the short options "-a", "-f", "-b", "-h" and "-i". The options "-f" and "-i" require a value, e.g "-f file.txt" or "-i 9" or "-i9" but not "-i=9". Short options without required value can be concatenated, e.g. "-abh". 
2. Variable name of long options (optional). In our example it is `opts`. If you have not specified long options before you have to omit this parameter.

`getopt("af:bhi:", opts)` with long options. `getopt("af:bhi:")` without long options.

The select-case statement looks appropriately: 

```
select case(getopt("af:bhi:", opts))
    case(char(0))
        exit
    case("a")
        print*, "option a"
    case("f")
        print*, "option f=",  trim(optarg) ! "trim" is quite useful to avoid trailing spaces
    case("b")
        print*, "option b"
    case("h")
        print*, "help-screen"
    case("i")
        print*, "option i=",  trim(optarg)
    end select
```

The variable "optarg" is a character array of 80 characters including trailing blanks. If you committed numbers and you want to do calculations you have to convert them to integers or reals.


## Full working example

The following full working example program make use of long and short options and is well documented. 

```
program f90getopt_sample
    ! Sample program for f90getopt function

    use f90getopt
    implicit none

    ! START for longopts only (optional)
    ! ----------------------------------
    ! option_s derived type:
    !   1st value = long option name (character array, max. 80)
    !   2nd value = if option has value (boolean)
    !   3rd value = short option name (single character), same as in getopt()
    ! option_s is not needed if you just use short options
    type(option_s) :: opts(3)
    opts(1) = option_s("alpha", .false., "a")
    opts(2) = option_s("beta",  .true.,  "b")
    opts(3) = option_s("help",  .false., "h")
    ! END longopts


    ! If no options were committed
    ! ----------------------------
    if (command_argument_count() .eq. 0) then
      print*, "ERROR: Program has options: -a. --alpha -b x --beta=x --beta x"
    end if


    ! START Processing options
    ! ------------------------
    ! Process short options one by one and long options if specified in option_s
    !
    ! getopt(optstr, longopt):
    !  - optstr = character of short option character without a space
    !             ":" after a character says that this option requires a value
    !  - opts   = longopts, if specified in option_s (optional)
    do
        select case(getopt("ab:h", opts))
            case(char(0))
                exit
            case("a")
                print*, "option alpha/a"
            case("b")
                print*, "option beta/b=",  trim(optarg) ! "trim" is quite useful to avoid trailing spaces
            case("h")
                print*, "help-screen"
        end select
    end do
    ! END processing options

end program f90getopt_sample
```



