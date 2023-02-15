These are my notes for generating a new test-ledger directory with snapshots, accounts, and a rocksdb

# go to .../solana
`% ./cargo build`
# put ../solana/target/debug into your path
  `% export PATH=$HOME/repos/solana/target/debug:$PATH`
# run validator
`% ./target/debug/solana-test-validator  --reset `
# configure to use local validator
`% solana config set --url http://127.0.0.1:8899 `
# confirm the cluster is reachable
`% solana transaction-count `
# create a wallet
`% solana-keygen new -o $HOME/.config/solana/id.json `
# check your balance
`% solana balance `
# give yourself some money
`% solana airdrop 10`
# do a simple transfer
`% solana transaction-count; solana transfer EPhgPANa5Rh2wa4V2jxt7YbtWa3Uyw4sTeZ13cQjDDB8 1 --allow-unfunded-recipient; solana transaction-count

  28
  Signature: 5n8vGanaw8XRLPYUkqahBXYGNi4DmJnkGU78L8PnvHQNZQRtTpjWxJQvhb3NWiLpNgQMVUdYzawsEg74Biga8Sy
  31
`

# Look in the test-ledger directory for a snapshot to be created

`  [~/.../solana/test-ledger](master) ls -ld snapshot*
  drwxr-xr-x 3 foo foo     25 Feb  8 07:14 snapshot
  -rw-r--r-- 1 foo foo 183632 Feb  8 07:14 snapshot-100-3u3LfCeBrJ6M8QeN48KRf2dJMvvG4EkA9JSuzda1G71p.tar.bz2
`

#) validate the ledger

`% solana-ledger-tool -l test-ledger verify`

# airdrop and transfer 

`
[~/repos/solana]{(v1.14.13)} solana airdrop 10

Requesting airdrop of 10 SOL

Signature: 54LRF4XcL18SiffyHrzFHLtv6e5sfDTbLA54BGSE4G53Z2DDYNXmUYHCYMVVFDKsTQ4JRQ1KGP38Bema4mTR1iPE

500000010 SOL
[~/repos/solana]{(v1.14.13)} solana transaction-count; solana transfer EPhgPANa5Rh2wa4V2jxt7YbtWa3Uyw4sTeZ13cQjDDB8 1 --allow-unfunded-recipient; solana transaction-count  
72

Signature: EBx7ukSFjerkzdrZqe4oSnehaubUiQpQ6NEhzR5SpuXoQsGxpaWg2r16MQ2XrVFQcaPfCGUVvFRNQsr23PD7Mu7

75
`

# Wait for the next 100 block boundry and then control-C the validator

[Resulting block](https://github.com/firedancer-io/firedancer/wiki/block)
