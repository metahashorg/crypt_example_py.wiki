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
usage: python crypt_example.py generate [-h]

Generate MH address

optional arguments:
  -h, --help  show this help message and exit
 ```

Output files for the "generate" function, for example:

- 0x00b20197ccec0a699ec7ddbb16e2431223edf14704da5ee4b3_private.pem - private key file
- 0x00b20197ccec0a699ec7ddbb16e2431223edf14704da5ee4b3_public.pub - public key file
- 0x00b20197ccec0a699ec7ddbb16e2431223edf14704da5ee4b3.txt - metahash address file

# Usage of fetch balance function

```shell
usage: python crypt_example.py fetch-balance [-h] --net NET --address ADDRESS

Get balance for MH address

optional arguments:
  -h, --help         show this help message and exit
  --net NET          name of network (test, dev, main, etc.)
  --address ADDRESS  MH address
 ```

# Usage of fetch history function

```shell
usage: python crypt_example.py fetch-history [-h] --net NET --address ADDRESS

Get history for MH address

optional arguments:
  -h, --help         show this help message and exit
  --net NET          name of network (test, dev, main, etc.)
  --address ADDRESS  MH address
 ```

# Usage of get transaction information function

```shell
usage: python crypt_example.py get-tx [-h] --net NET --hash HASH

Get transaction information by hash

optional arguments:
  -h, --help   show this help message and exit
  --net NET    name of network (test, dev, main, etc.)
  --hash HASH  transaction hash
 ```

# Usage of create transaction function

```shell
usage: python crypt_example.py create-tx [-h] --net NET --to TO --value VALUE
                                         [--nonce NONCE] --privkey PRIVKEY
                                         [--data DATA]

Create transaction from input params

optional arguments:
  -h, --help         show this help message and exit
  --net NET          name of network (test, dev, main, etc.)
  --to TO            to MH wallet address
  --value VALUE      value to send
  --nonce NONCE      number of outgoing transactions + 1
  --privkey PRIVKEY  path to private key file
  --data DATA        data to send
 ```

# Usage of send transaction function

```shell
usage: python crypt_example.py send-tx [-h] --net NET --to TO --value VALUE
                                       --privkey PRIVKEY [--data DATA]

Create transaction and sending

optional arguments:
  -h, --help         show this help message and exit
  --net NET          name of network (test, dev, main, etc.)
  --to TO            to MH wallet address
  --value VALUE      value to send
  --privkey PRIVKEY  path to private key file
  --data DATA        data to send
 ```