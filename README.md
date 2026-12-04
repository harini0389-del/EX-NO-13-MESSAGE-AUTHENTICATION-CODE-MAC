# EX-NO-13-MESSAGE-AUTHENTICATION-CODE-MAC

## AIM:
To implement MESSAGE AUTHENTICATION CODE(MAC)

## ALGORITHM:

1. Message Authentication Code (MAC) is a cryptographic technique used to verify the integrity and authenticity of a message by using a secret key.

2. Initialization:
   - Choose a cryptographic hash function \( H \) (e.g., SHA-256) and a secret key \( K \).
   - The message \( M \) to be authenticated is input along with the secret key \( K \).

3. MAC Generation:
   - Compute the MAC by applying the hash function to the combination of the message \( M \) and the secret key \( K \): 
     \[
     \text{MAC}(M, K) = H(K || M)
     \]
     where \( || \) denotes concatenation of \( K \) and \( M \).

4. Verification:
   - The recipient, who knows the secret key \( K \), computes the MAC using the received message \( M \) and the same hash function.
   - The recipient compares the computed MAC with the received MAC. If they match, the message is authentic and unchanged.

5. Security: The security of the MAC relies on the secret key \( K \) and the strength of the hash function \( H \), ensuring that an attacker cannot forge a valid MAC without knowledge of the key.

## Program:
```

#include <stdio.h>
#include <string.h>

int main()
{
    char message[100], key[100];
    unsigned int mac = 0;

    printf("Enter the message: ");
    fgets(message, sizeof(message), stdin);
    message[strcspn(message, "\n")] = '\0';

    printf("Enter the secret key: ");
    fgets(key, sizeof(key), stdin);
    key[strcspn(key, "\n")] = '\0';

    // MAC Generation
    for (int i = 0; message[i] != '\0'; i++)
        mac = (mac * 31 + message[i]) % 1000000007;

    for (int i = 0; key[i] != '\0'; i++)
        mac = (mac * 31 + key[i]) % 1000000007;

    printf("\nGenerated MAC: %u\n", mac);

    // MAC Verification
    unsigned int verify = 0;

    for (int i = 0; message[i] != '\0'; i++)
        verify = (verify * 31 + message[i]) % 1000000007;

    for (int i = 0; key[i] != '\0'; i++)
        verify = (verify * 31 + key[i]) % 1000000007;

    if (mac == verify)
        printf("MAC Verification: SUCCESS\n");
    else
        printf("MAC Verification: FAILED\n");

    return 0;
}

```
## Output:
```
Enter the message: Harini M
Enter the secret key: secret

Generated MAC: 527710128
MAC Verification: SUCCESS

```
<img width="516" height="252" alt="image" src="https://github.com/user-attachments/assets/b4328122-67b5-4234-9b4a-f8b1bdd06366" />


## Result:
The program is executed successfully.
