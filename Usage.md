# Common usage

```shell
usage: python crypt_example_bin.py [functions]

Crypt example python

optional arguments:
  -h, --help        show this help message and exit

List of functions:
  
    generate        generate MH address to mh_address.txt
    fetch-balance   get balance for MH address
    fetch-history   get history for MH address
    get-tx          get transaction information by hash
    create-tx       create transaction using input params
    send-tx         create and send transaction
```

# Usage of generate function

```shell
usage: python crypt_example.py generate
 ```

Output files for the "generate" function:

- mh_private.pem - private key file
- mh_public.pub - public key file
- mh_address.txt - metahash address file

# Usage of fetch balance function

```shell
usage: python crypt_example.py fetch-balance [args]

Get balance for MH address

arguments:
  --net NET          name of network (test, dev, main, etc.)
  --address ADDRESS  MH address
 ```

# Usage of fetch history function

```shell
usage: python crypt_example.py fetch-history [args]

Get history for MH address

arguments:
  --net NET          name of network (test, dev, main, etc.)
  --address ADDRESS  MH address
 ```

# Usage of get transaction information function

```shell
usage: python crypt_example.py get-tx [args]

Get transaction information by hash

arguments:
  --net NET    name of network (test, dev, main, etc.)
  --hash HASH  transaction hash
 ```

# Usage of create transaction function

```shell
usage: python crypt_example.py create-tx [args]

Create transaction from input params

arguments:
  --net NET          name of network (test, dev, main, etc.)
  --to TO            to MH wallet address
  --value VALUE      value to send
  --nonce NONCE      number of outgoing transactions + 1
  --pubkey PUBKEY    path to public key file
  --privkey PRIVKEY  path to private key file
  --data DATA        data to send (only test-net)
 ```

# Usage of send transaction function

```shell
usage: python crypt_example.py send-tx [args]

Create transaction and sending

arguments:
  --net NET          name of network (test, dev, main, etc.)
  --to TO            to MH wallet address
  --value VALUE      value to send
  --pubkey PUBKEY    path to public key file
  --privkey PRIVKEY  path to private key file
  --data DATA        data to send (only test-net)
 ```