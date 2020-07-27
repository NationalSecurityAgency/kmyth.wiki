This page is specifically about the TPM 2.0. For TPM 1.2's see [here.](kmyth-tpm1-details)

## Enabling the TPM 2.0


## Kmyth Tools


### kmyth-seal  
1. Create the Client Wrapping Key
2. Encrypt the Client Authentication Private Key using the Client Wrapping Key and the specified cipher suite
3. Create the Storage Key
4. Seal the Client Wrapping Key using the Storage Key
5. Clear the Client Wrapping Key from memory within kmyth-seal
6. Clear the Client Authentication Private key from memory within kmyth-seal
7. Record the encrypted Storage Key, the cipher suite used by the Client Wrapping Key, the encrypted Client Wrapping Key, and the encrypted CAPK in a file

The files containing the recorded information are known as .ski files, and their format is [described below](kmyth-tpm2-details#file-structure). The format of the .ski files does change between the TPM 1.2 and TPM 2.0.

### kmyth-unseal  
1. Read and parse the .ski file
2. Unseal the Client Wrapping Key
3. Decrypt the Client Authentication Private Key
4. Clear the Client Wrapping Key from memory within kmyth-unseal
5. Output the Client Authentication Private Key (to a file to stdout)
6. Clear the Client Authentication Private key from memory within kmyth-unseal

### kmyth-getkey  
1. Use the kmyth-unseal process to access the Client Authentication Private Key
2. Use the Client Authentication Private Key to establish a TLS connection with the key server
3. Clear Client Authentication Private Key from memory within kmyth-getkey
4. Retrieve the Operational Key from the key server
5. Close the TLS connection
6. Output the Operational Key (to file or stdout)
7. Clear the Operational Key from memory within kmyth-getkey

## Programmatic API

## File Structure
