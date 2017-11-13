# Tesztgenerátor használata (Klee)
## Klee telepítése
http://klee.github.io/build-llvm34/

## Jansson library előkészítése
    export LLVM_COMPILER=clang
    export LLVM_CC_NAME=clang-3.5
    CC=wllvm ./configure
    make
    mkdir bc_file
    cp src/.libs/libjansson.a ./bc_file
    cd bc_file
    extract-bc -b libjansson.a -l llvm-link-3.5

## Teszt#1 elkészítése
```C
#include <jansson.h>
#include <klee/klee.h>
static int test_insert(int _int1)
{
    json_t *array, *int1, *int2, *int3;
    int i;

    array = json_array();
    int1 = json_integer(_int1);

    if(json_integer_value(int1) != 100) {
        json_decref(int1);
        json_decref(int2);
        json_decref(int3);
        json_decref(array);
        return 1;
    }
    return 0;
}

int main(int argc, char *argv[]) {
    int _int1;
    klee_make_symbolic(&_int1, sizeof(_int1), "int1");

    return test_insert(_int1);
}
```
## Teszt#1 futtatása
    clang-3.5 -I ~/Teszteles/klee/include -emit-llvm -c -g mytest2.c
    klee --link-llvm-lib=libjansson.a.bc mytest.bc

## Teszt#1 eredmény
![Klee mytest2.c Output](https://github.com/AdamK90/training-project-lab/blob/master/klee_mytest2_out.png)
![Klee mytest2.c Test Paths](https://github.com/AdamK90/training-project-lab/blob/master/klee_mytest2_test_paths.png)
