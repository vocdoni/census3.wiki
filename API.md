
### Add new contract
```
{
  "id": "req-2345679",
  "request": {
    "method": "addContract",
    "contract": "0x1234...",
    "timestamp": 1556110671
  },
  "signature": "hexString"
}
```

### Delete contract
```
{
  "id": "req-2345679",
  "request": {
    "method": "delContract",
    "contract": "0x1234...",
    "timestamp": 1556110671 
  },
  "signature": "hexString"
}
```

### Get Merkle Root

Returns the Merkle Root for a specific token contract and block.

```
{
  "id": "req-2345679",
  "request": {
    "method": "getRoot",
    "contract": "0x1234...",
    "block": 10901001,
    "timestamp": 1556110671
  },
}
```

### Get Merkle Proof

Get the Merkle Proof for a specific token contract and a block number (ethereum).

The address for the merkle proof is obtained from the signature.

```
{
  "id": "req-2345679",
  "request": {
    "method": "getProof",
    "contract": "0x1234...",
    "block": 10901001,
    "timestamp": 1556110671
  },
  "signature": "hexString"
}
```

### Check Merkle Proof

Checks a Merkle Proof for a specific token contract and a block number (ethereum).

```
{
  "id": "req-2345679",
  "request": {
    "method": "checkProof",
    "root": "0x1234...",
    "proof": "0x1234...",
    "address": "0x1234...",
    "amount": 74,
    "timestamp": 1556110671
  },
}
```