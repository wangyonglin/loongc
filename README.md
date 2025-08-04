# loongc

```
#                                               -*- Autoconf -*-
# Process this file with autoconf to produce a configure script.

AC_PREREQ([2.71])
AC_INIT([loongc], [0.0.1], [hi@wangyonglin.com])

AM_INIT_AUTOMAKE([-Wall -Werror foreign])
AC_CONFIG_SRCDIR([user/main.c])
AC_PROG_RANLIB
AC_CONFIG_SRCDIR([external/iniparser/dictionary.h])
AC_CONFIG_HEADERS([config.h])



# Checks for programs.
AC_PROG_CC

# Checks for libraries.

# Checks for header files.
AC_CHECK_HEADERS([inttypes.h stdint.h])

# Checks for typedefs, structures, and compiler characteristics.
AC_TYPE_INT64_T
AC_TYPE_SIZE_T
AC_TYPE_UINT64_T

# Checks for library functions.
AC_FUNC_MALLOC
AC_CHECK_FUNCS([memmove memset strchr strtol strtoumax])

AC_CONFIG_FILES([Makefile])
AC_CONFIG_FILES([external/iniparser/Makefile])
AC_CONFIG_FILES([user/Makefile])

AC_OUTPUT
```