Sample program at http://github.com/mrsmkl/coindrop

Truebit tasks have to be written in a language that can be compiled into WebAssembly, for example C.
For input and output, the normal system calls for file system access should work. Later in the tutorial we explain how to add files, and how they can be constructed in the blockchain.

In our example, we assume that the users can enter following kind of transactions into the blockchain:
1. First field is the address of the user
2. Second field is the monetary value, ether
3. Additional data, here they are x and y coordinates.
```c
struct data {
    uint8_t *addr;
    uint8_t *value;
    uint8_t *x;
    uint8_t *y;
};
```

Reading a single 256-bit value from the file. Standard output is currently only used for debugging, they are not stored anywhere
```c
uint8_t *get_bytes32(FILE *f) {
    uint8_t *res = malloc(32);
    int ret = fread(res, 1, 32, f);
    printf("Got %i\n", ret);
    if (ret != 32) {
        printf("Error %i: %s\n", ferror(f), strerror(ferror(f)));
        free(res);
        return 0;
    }
    return res;
}
```

Read the record that represents the transaction:
```c
struct data get_data(FILE *f) {
    struct data res;
    res.addr = get_bytes32(f);
    res.value = get_bytes32(f);
    res.x = get_bytes32(f);
    res.y = get_bytes32(f);
    return res;
}
```

This is the main program, it will be called by Truebit system. First it opens the files for input and output.
```c
int main(int argc, char **argv) {
    FILE *input = fopen("input.data", "rb");

    if (!input) {
        fprintf(stderr, "Error: Cannot read input.data\n");
        return 1;
    }
    FILE *output = fopen("output.data", "wb");
    if (!output) {
        fprintf(stderr, "Error: Cannot open output.data for writing\n");
        return 1;
    }
```

Then each transaction is processed. Here we just output the address and corresponding value. This means that the ether can be paid back to the users.
```c
    
    while (1) {
        struct data record = get_data(input);
        if (record.addr == 0) break;
        
        fwrite(record.addr, 1, 32, output);
        fwrite(record.value, 1, 32, output);
        
    }
    fclose(input);
    fclose(output);
    return 0;
}
```

This file can be compiled using command
```
emcc -o simple.js simple.c
```

