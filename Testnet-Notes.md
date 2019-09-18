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
    --payment-amount 1 \
    --amount 10000 \
    --private-key ./keys/account.priv

# Check state of account
casperlabs-client \
    --host deploy.casperlabs.io \
    --port 40401 \
    query-state \
    --block-hash 9e8d884d2ad8e93cf7d9d5c20ffe9dda5d8ecbf52e055708641cad0b5e6e84e7 \
    --key 932964fb2b9a517a9bbf763bfb055d5d4299c293c8ad9fcac31278e0d88911d6 \
    --type address
## Sample Output
account {
  public_key: "932964fb2b9a517a9bbf763bfb055d5d4299c293c8ad9fcac31278e0d88911d6"
  nonce: 0
  purse_id {
    uref: "30c4e2d3583677d92e7529f14099757b599de22b65a1a02e97513258761076f6"
    access_rights: READ_ADD_WRITE
  }
  known_urefs {
    name: "mint"
    key {
      uref {
        uref: "6237d9e60c5ae04cc700463e58edbda16b3a766407a3d6280ce766a1d5de399e"
        access_rights: READ
      }
    }
  }
  known_urefs {
    name: "pos"
    key {
      uref {
        uref: "1140d9846ed9047b8818f548a1ba514fc5a429e3b60198bdb66c8f5f9b458a82"
        access_rights: READ
      }
    }
  }
  known_urefs {
    name: "uref-3fc74dfdafa61a758d8e61d53e2096b6d7a769e9887e84fcf2ac811b6a0726c0-001"
    key {
      uref {
        uref: "3fc74dfdafa61a758d8e61d53e2096b6d7a769e9887e84fcf2ac811b6a0726c0"
        access_rights: READ
      }
    }
  }
  known_urefs {
    name: "uref-e953a1dc4fa8ac8c7e1676f2af1ad5a8cd1a53029f3638e6e1e16314faa07c87-007"
    key {
      uref {
        uref: "e953a1dc4fa8ac8c7e1676f2af1ad5a8cd1a53029f3638e6e1e16314faa07c87"
        access_rights: READ
      }
    }
  }
  associated_keys {
    public_key: "932964fb2b9a517a9bbf763bfb055d5d4299c293c8ad9fcac31278e0d88911d6"
    weight: 1
  }
  action_thresholds {
    deployment_threshold: 1
    key_management_threshold: 1
  }
  account_activity {
    key_management_last_used: 0
    deployment_last_used: 0
    inactivity_period_limit: 100
  }
}
# Check uref of account pos
casperlabs-client \
    --host deploy.casperlabs.io \
    --port 40401 \
    query-state \
    --block-hash 9e8d884d2ad8e93cf7d9d5c20ffe9dda5d8ecbf52e055708641cad0b5e6e84e7 \
    --key 1140d9846ed9047b8818f548a1ba514fc5a429e3b60198bdb66c8f5f9b458a82 \
    --type uref

casperlabs-client \
    --host deploy.casperlabs.io \
    --port 40401 \
    query-state \
    --block-hash 9e8d884d2ad8e93cf7d9d5c20ffe9dda5d8ecbf52e055708641cad0b5e6e84e7 \
    --key e953a1dc4fa8ac8c7e1676f2af1ad5a8cd1a53029f3638e6e1e16314faa07c87 \
    --type uref
```

# 4. Run the Node
```bash
mkdir /opt/casper-data
casperlabs-engine-grpc-server ~/opt/casper-data/.casper-node.sock
```

```bash
casperlabs-node run \
    --server-data-dir /opt/casper-data \
    --tls-key /opt/casper-hack/keys/node.key.pem \
    --tls-certificate /opt/casper-hack/keys/node.certificate.pem \
    --casper-validator-private-key-path /opt/casper-hack/keys/validator-private.pem \
    --casper-validator-public-key-path /opt/casper-hack/keys/validator-public.pem \
    --server-bootstrap "casperlabs://a605c8ddc4ed3dc9b881bfe006cc8175fb31e125@100.24.117.48?protocol=40400&discovery=40404"

casperlabs-client \
    --host deploy.casperlabs.io \
    --port 40401 \
    balance \
    --address 932964fb2b9a517a9bbf763bfb055d5d4299c293c8ad9fcac31278e0d88911d6 \
    --block-hash b43f7a4c9282c285f3bdbedea3526fdcae4bc35d56d7b2945a5e4e8aa2e78cf7

casperlabs-client \
    --host deploy.casperlabs.io \
    --port 40401 \
    balance \
    --address 2ce8472214d2c8127d869194775592224ef399cd30b5a703fab41ba848d60de9 \
    --block-hash b43f7a4c9282c285f3bdbedea3526fdcae4bc35d56d7b2945a5e4e8aa2e78cf7

```