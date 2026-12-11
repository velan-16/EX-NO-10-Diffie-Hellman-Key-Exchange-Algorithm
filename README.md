# EX-NO-10-DIFFIE-HELLMAN-KEY-EXCHANGE-ALGORITHM

## DEVELOPED BY: SUGAVELAN

## REG NO: 212225040434

## AIM:

To implement the Diffie-Hellman Key Exchange Algorithm in Cryptography using C programming.

## ALGORITHM:

1. Start the program.
2. Select a prime number `p` and a primitive root `g`.
3. Alice and Bob independently select their private keys.
4. Calculate Alice's public key using `A = g^a mod p`.
5. Calculate Bob's public key using `B = g^b mod p`.
6. Exchange the public keys.
7. Alice calculates the shared secret key using `K1 = B^a mod p`.
8. Bob calculates the shared secret key using `K2 = A^b mod p`.
9. Verify that both shared secret keys are equal.
10. Display the shared secret key.
11. Stop the program.

## PROGRAM:

```c
/* DEVELOPED BY: SUGAVELAN
   REG NO: 212225040434
   EX NO: 10 - DIFFIE HELLMAN */

#include <stdio.h>

int power(int a, int b, int p)
{
    int res = 1;

    for(int i = 0; i < b; i++)
        res = (res * a) % p;

    return res;
}

int main()
{
    int p = 23, g = 5;

    int a = 6, b = 15;

    int A, B, key1, key2;

    A = power(g, a, p);
    B = power(g, b, p);

    key1 = power(B, a, p);
    key2 = power(A, b, p);

    printf("Prime number: %d\n", p);
    printf("Primitive root: %d\n", g);

    printf("Alice public key: %d\n", A);
    printf("Bob public key: %d\n", B);

    printf("Alice shared key: %d\n", key1);
    printf("Bob shared key: %d\n", key2);

    if(key1 == key2)
        printf("Shared secret key established successfully");

    return 0;
}
```

## OUTPUT:

```text
Prime number: 23
Primitive root: 5
Alice public key: 8
Bob public key: 19
Alice shared key: 2
Bob shared key: 2
Shared secret key established successfully
```

## RESULT:

Thus, the Diffie-Hellman Key Exchange Algorithm was implemented successfully using C programming, and both parties generated the same shared secret key.

