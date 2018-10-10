# Input

For creating transaction you need:

- private key,
- public key,
- target Metahash address.

# Example

For example, private key is

```shell
307402010104204b9f2df5839a8996c9bc7bcb53a9f43090672e2b98e0ee0d369e11410896c485a00706052b8104000aa1440342000409219236737f7bce951c397bdb80f58b5b0943421d05b12b47e8927a58751d19d5554d537d10462bb93ab16674a6864fa8423b59229952098c5a39151a62972e
```

public key is

```shell
3056301006072a8648ce3d020106052b8104000a0342000409219236737f7bce951c397bdb80f58b5b0943421d05b12b47e8927a58751d19d5554d537d10462bb93ab16674a6864fa8423b59229952098c5a39151a62972e
```

target Metahash address is

```shell
0x00310693853b38a469b3b72121fac3a84fff6ece83680beaf6
```

## Without data

We want to send **value=1** to target Metahash address. This is the first transaction (**nonce=1**). We don't send data (**data** is empty) as well as fee for this transaction (**fee=0**).

Signed text (to (without 0x), value, fee, nonce, data counter, data) looks as follows:

```shell
00310693853b38a469b3b72121fac3a84fff6ece83680beaf601000100
```

After that this string is converted to binary format, and then binary data is signed with a private key. [More information](https://developers.metahash.org/hc/en-us/articles/360002712193-Getting-started-with-Metahash-network#h_896165069481524484540449) about signing data.

As a result the following transaction will be created:

```shell
{
    "jsonrpc": "2.0",
    "method": "mhc_send",
    "params": {
        "to": "0x00310693853b38a469b3b72121fac3a84fff6ece83680beaf6",
        "value": "1",
        "fee": "0",
        "nonce": "1",
        "data": "",
        "pubkey": "3056301006072a8648ce3d020106052b8104000a0342000409219236737f7bce951c397bdb80f58b5b0943421d05b12b47e8927a58751d19d5554d537d10462bb93ab16674a6864fa8423b59229952098c5a39151a62972e",
        "sign": "30440220495ce5301b2f6896f835fe91e0dc835f1cc5f9723d5cf9529a925b4c02513b6002202a7c80a4d6e63a19d84840999bb650dcc8136701e1e343759e9ea6671c5bee0d"
    }
}
```

## With data

If we want to send data (**data="qwerty"**), fee for this transaction must be not less than the length of data before converting to hex, i.e **fee=6**.

Signed text in this case looks as follows:

```shell
00310693853b38a469b3b72121fac3a84fff6ece83680beaf601060100
```

And transaction is

```shell
{
    "jsonrpc": "2.0",
    "method": "mhc_send",
    "params": {
        "to": "0x00310693853b38a469b3b72121fac3a84fff6ece83680beaf6",
        "value": "1",
        "fee": "6",
        "nonce": "1",
        "data": "717765727479",
        "pubkey": "3056301006072a8648ce3d020106052b8104000a0342000409219236737f7bce951c397bdb80f58b5b0943421d05b12b47e8927a58751d19d5554d537d10462bb93ab16674a6864fa8423b59229952098c5a39151a62972e",
        "sign": "304502206d226744564b2b453feaaaff0e69e61e485be7f6b38eef0c5db3eb3e71841d75022100d0a6c964661a609c511950ee7c7e64d2186d1530d4fa4723abc80ee61e0e12fd"
    }
}
```