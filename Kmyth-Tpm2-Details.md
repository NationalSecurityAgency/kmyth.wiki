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
Kmyth provides access to the TPM without requiring detailed knowledge of the TPM. There is a programmatic API for Kmyth that exposes the core functionality of the TPM but handles many of the underlying details. These tools use [the TPM2 TSS](https://github.com/tpm2-software/tpm2-tss) to communicate with the TPM. Below are some examples taken from the source code. Kmyth uses Doxygen to produce more complete code docs when the source is built.

    int tpm2_init_connection(TSS2_SYS_CONTEXT ** sapi_ctx)

This function initializes the TPM by creating the required context, and it is needed for any/all calls to the TPM.

There are other tools available for creating objects:

    int tpm2_kmyth_create_sk(TSS2_SYS_CONTEXT * sapi_ctx, TPM2_HANDLE srk_handle, TPM2B_AUTH srk_authVal,TPM2B_AUTH sk_authVal,
                             TPML_PCR_SELECTION sk_pcrList,TPM2B_DIGEST sk_authPolicy, TPM2_HANDLE * sk_handle, TPM2B_PRIVATE * sk_private,
                             TPM2B_PUBLIC * sk_public)
    int tpm2_kmyth_create_object(TSS2_SYS_CONTEXT * sapi_ctx, SESSION * createObjectAuthSession, TPM2_HANDLE parent_handle, 
                                 TPM2B_AUTH parent_auth, TPML_PCR_SELECTION parent_pcrList, TPM2B_SENSITIVE_CREATE object_sensitive, 
                                 TPM2B_PUBLIC object_template, TPML_PCR_SELECTION object_pcrSelect, TPM2_HANDLE object_dest_handle, 
                                 TPM2B_PRIVATE * object_private, TPM2B_PUBLIC * object_public)

These tools create objects used by the TPM. In the case of these two, they create the storage key and data object to be encrypted, and they 
handle the details of object creation for the developer. 

There are more helper functions, but these are not necessary for a user to learn in order to use the programmatic API. Kmyth ships with a couple key functions that allow a developer to use the TPM in a straightforward fashion.

    int tpm2_kmyth_seal(char *input_path,
                        char *output_path,
                        char *auth_string,
                        char *pcrs_string,
                        char *owner_auth_passwd, char *cipher_string)

The tpm2_kmyth_seal function takes in the required information and produces encrypted/sealed data for the user. A developer using this function does not need to implement any TPM-specific code themselves. The function handles the TPM calls internally.

    int tpm2_kmyth_unseal(char *input_path,
                          char **default_out_path,
                          char *auth_string,
                          char *owner_auth_passwd,
                          uint8_t ** output_data, size_t *output_size)

The tpm2_kmyth_unseal function handles the TPM calls for the developer as well, parsing the input .ski file and returning the original plaintext data. 


## File Structure
