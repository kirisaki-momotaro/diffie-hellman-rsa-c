# Diffie–Hellman and RSA in C

**October 2022 · Assignment 1**<br>
C · GNU Multiple Precision Arithmetic Library (GMP) · [Assignment brief](%CE%97%CE%A1%CE%A5%20413_%20Assignment%201%20%282022%29.pdf)

I wrote two command-line programs for this exercise. One simulates both sides of a Diffie–Hellman exchange and checks that they agree on a value. The other generates an RSA key pair and uses it to encrypt and decrypt files.

**Use disposable inputs only.** The exchange program prints private inputs and writes the shared value to a file. The RSA program saves its keys in the working directory. Keep real keys and personal files out of these exercises.

## Diffie–Hellman · Two calculations, one result

```mermaid
flowchart LR
    A["Participant A"] -->|"A’s public value"| B["Participant B"]
    B -->|"B’s public value"| A
    A --> SA["A’s result"]
    B --> SB["B’s result"]
    SA --> C{"Equal?"}
    SB --> C
    C -->|Yes| O["Write the shared value"]
```

[The exchange program](dh_assign_1.c) runs both participants in a single process. It writes the two public values to the output file, then adds the shared value if the two independently calculated results match.

The command-line parser reads the numeric inputs as integers before passing them to GMP. Keep those inputs at or below 2,147,483,647, as noted in the original implementation.

## RSA · From text to bytes and back

[The file program](rsa_assign_1.c) has three modes.

| Mode | Input | Output |
| --- | --- | --- |
| Generate (`-g`) | Two numbers entered at the prompts | A public and a private key file |
| Encrypt (`-e`) | An input file and a key file | Eight bytes per input byte |
| Decrypt (`-d`) | The encrypted file and the matching key file | One byte per eight-byte block |

For example, the three ASCII characters `CAT` occupy three bytes without a trailing newline. The exercise writes one eight-byte block per character, so the encrypted file occupies **24 bytes**. This layout is specific to the assignment.

The number prompts use 1,024-byte buffers and read up to 1,023 characters each. Generating a new pair overwrites the existing key files in the current folder.

## Build

Install GCC, Make and the GMP development headers. Run `make` from the repository root. The [Makefile](Makefile) builds `dh_assign_1` and `rsa_assign_1` and links both against GMP.

The original build used GCC 11.3 on Ubuntu 22.04. The [assignment brief](%CE%97%CE%A1%CE%A5%20413_%20Assignment%201%20%282022%29.pdf) lists the command-line options and examples for each program.
