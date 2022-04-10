The following full working example program make use of

* long and short options with and without arguments
* automated checking for numbers in option's  arguments
* converting argument character output to numbers
* mandatory options
* error handling
* help and version output

and is well documented. 

## Code

```f90
! This program is free software: you can redistribute it and/or modify
! it under the terms of the GNU General Public License as published by
! the Free Software Foundation, either version 3 of the License, or
! (at your option) any later version.
!
! This program is distributed in the hope that it will be useful,
! but WITHOUT ANY WARRANTY; without even the implied warranty of
! MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
! GNU General Public License for more details.
!
! You should have received a copy of the GNU General Public License
! along with this program.  If not, see <http://www.gnu.org/licenses/>.

program f90getopt_mult
! Sample program for f90getopt function
! Multiplies alpha and beta

! Machine and compiler independent unit number for stderr (error output)
#ifdef f2003
use, intrinsic :: iso_fortran_env, only : stderr=>error_unit
#else
#define stderr 0
#endif

    use f90getopt ! Provide f90getopt's features

    ! Local declarations
    implicit none
    double precision :: m1, m2               ! Multiplier
    logical          :: a_present, b_present ! flags for mandatory options

    ! Declaration of longopts only (optional)
    ! ----------------------------------
    ! option_s derived type:
    !   1st value = long option name (character array, max. 80)
    !   2nd value = if option has value (boolean)
    !   3rd value = short option name (single character), same as in getopt()
    ! option_s is not needed if you just use short options
    type(option_s) :: opts(4)
    opts(1) = option_s("alpha",   .true.,  "a") ! has argument
    opts(2) = option_s("beta",    .true.,  "b") ! has argument
    opts(3) = option_s("help",    .false., "h") ! has no argument
    opts(4) = option_s("version", .false., "v") ! has no argument

    ! Local inits
    m1        = 0d0
    m2        = 0d0
    a_present = .false.
    b_present = .false.


    ! If no options were committed
    ! ----------------------------
    if (command_argument_count() .eq. 0) then
      write(stderr,*) "ERROR: Program has options. Use options -h or --help for details"
    end if

    ! Processing options
    ! ------------------------
    ! Process short options one by one and long options if specified in option_s
    !
    ! getopt(optstr, longopt):
    !  - optstr = character of short option character without a space
    !             ":" after a character says that this option requires a value
    !  - opts   = longopts, if specified in option_s (optional)
    do
        select case(getopt("a:b:hv", opts))
            case(char(0))
                exit
            case("a") ! option -a --alpha
                a_present = .true. ! a is mandatory
                if (isnum(trim(optarg)) > 0) then ! Check for number in "optarg"
                    read(optarg,*) m1 ! Convert character string to double precision
                else
                    write(stderr,*) "ERROR: Option -a or --alpha is not a number."
                end if
            case("b") ! option -b --beta
                b_present = .true. ! b is mandatory
                if (isnum(trim(optarg)) > 0) then ! Check for number in "optarg"
                    read(optarg,*) m2 ! Convert character string to double precision
                else
                    write(stderr,*) "ERROR: Option -b or --beta is not a number."
                end if
            case("h") ! help output
                write(*, '(/,(A/),/,5(A/),/,4(A/))')&
                    "f90getopt_mult multiplies 2 numbers",&
                    "Usage: f90getopt_mult [-hv] [-a X] [-b X]",&
                    "  -h    --help      Print this help screen",&
                    "  -v    --version   Print version information",&
                    "  -a X  --alpha=X   multiplier 1",&
                    "  -b X  --beta =X   multiplier 2",&
                    "Examples:",&
                    "  f90getopt_mult -a 5.2 -b 8.9",&
                    "  f90getopt_mult -alpha=5.2 -beta=8.9",&
                    "  f90getopt_mult -vh"
            case("v") ! version output
                write(*,*) "Version 1.0.0"
        end select
    end do

    ! Processing and output of the data and result
    if (a_present .and. b_present) then
        write(*,*) "Result of ", m1, " * ", m2, "=", m1 * m2
    else if (a_present .and. (.not. b_present)) then
        write(stderr,*) "ERROR: Options -b (--beta) with argument is missing"
    else if (b_present .and. (.not. a_present)) then
        write(stderr,*) "ERROR: Options -a (--alpha) with argument is mising"
    end if

end program f90getopt_mult
```

## Build

Put `f90getopt.f90` and your sample program from above (let's say `f90getopt_mult.F90`) in the same directory and change to this directory with the `cd` command in the terminal (or Windows command prompt). Then type:

```
gfortran f90getopt.F90 f90getopt_mult.F90 -o f90getopt_mult
```

You can omit `.exe` in `-o f90getopt_mult` on Windows. Please be advised that the capital F90 file extensions are important to use the pre-processor directives. 

to compile it.

## Run

You can run it by e.g.: 
* `./f90getopt_mult -a 5.2 -b 8.9`
* `./f90getopt_mult -alpha=5.2 -beta=8.9`
* `./f90getopt_mult -vh`