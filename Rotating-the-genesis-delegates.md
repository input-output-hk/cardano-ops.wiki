```
for f in keys/delegate-keys/delegate{1..3}.{skey,vkey,counter}; do
  mv "$f" "$f.old"
done
```
```
for i in {1..3}; do
  cardano-cli shelley genesis key-gen-delegate \
    --signing-key-file keys/delegate-keys/delegate$i.skey \
    --verification-key-file keys/delegate-keys/delegate$i.vkey \
    --operational-certificate-issue-counter-file keys/delegate-keys/delegate$i.counter
done
```
```
for i in {1..3}; do
  cardano-cli shelley governance create-genesis-key-delegation-certificate \
    --genesis-delegate-verification-key-file keys/delegate-keys/delegate$i.vkey \
    --genesis-verification-key-file keys/genesis-keys/genesis$i.vkey \
    --vrf-verification-key-file keys/delegate-keys/delegate$i.vrf.vkey \
    --out-file delegate$i-key-rotate.cert
done
```

```
new-KES-keys-at-period <current KES period>
```
