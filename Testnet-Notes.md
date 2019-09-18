# Building
docker build -f ubuntu.dockerfile -t casper-core .
## Debug Interactively
docker run --rm -it casper-core 

### Test Commands
```bash
casperlabs-client

casperlabs-node
```

### Generating Keys
```bash
mkdir keys
./key-management/gen-keys.sh keys
```
### Download Contracts
```bash
mkdir contracts
cd contracts
curl http://repo.casperlabs.io/casperlabs/repo/dev/system-contracts.tar.gz --output contracts.tar.gz
tar -zxvf contracts.tar.gz
```
## Joining Testnet
1. Get Account from Website (https://clarity.casperlabs.io/#/)
```bash
# TestNode1

Pubkey(base64): kylk+yuaUXqbv3Y7+wVdXUKZwpPIrZ/KwxJ44NiJEdY=
Pubkey(base16): 932964fb2b9a517a9bbf763bfb055d5d4299c293c8ad9fcac31278e0d88911d6
PrivKey(base64): J3IJCZhMqlCK8Ujea0tCHmW/EHXDFsa40/EW0f3MOzqTKWT7K5pRepu/djv7BV1dQpnCk8itn8rDEnjg2IkR1g==
Privkey(base16): 27720909984caa508af148de6b4b421e65bf1075c316c6b8d3f116d1fdcc3b3a932964fb2b9a517a9bbf763bfb055d5d4299c293c8ad9fcac31278e0d88911d6
```

2. Request Tokens and Get the Deploy Hash
```bash
Timestamp	Account	Deploy Hash	Status
9/18/2019, 10:49:22 AM	TestNode1	<deploy_hash_here>
```
Query the Deploy hash
```bash
casperlabs-client --host deploy.casperlabs.io --port 40401 show-deploy <deploy_hash>
```

3. Start a Testnet Node
```bash
casperlabs-client \
    --host deploy.casperlabs.io \
    --port 40401 \
    balance \
    -a 932964fb2b9a517a9bbf763bfb055d5d4299c293c8ad9fcac31278e0d88911d6 \
    -b 9e8d884d2ad8e93cf7d9d5c20ffe9dda5d8ecbf52e055708641cad0b5e6e84e7

casperlabs-client \
    --host deploy.casperlabs.io \
    --port 40401 \
    bond \
    --amount 1000000 \
    --nonce 1 \
    --private-key ./keys/account.priv \
    --session contracts/pos.wasm
```