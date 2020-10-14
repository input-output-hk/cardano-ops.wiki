First checkout cardano-ops, from there:

# Create globals topology files from templates.

```
cp globals-shelley-dev.nix globals-<my env>.nix
ln -s globals-<my env>.nix globals.nix

cp topologies/shelley-dev.nix topologies/<my env>.nix
```

Then customize `globals-<my env>.nix` (at least `environmentName` to match `<my env>`) and `topology/<my env>.nix` as needed.

# Enter the nix-shell

run
```
nix-shell
```
which will provides the correct environnement for deployment and also cardano-cli bash completion.
# Generate Genesis and keys


# 

# Deploy locally (libvirtd) or on AWS

## For AWS deployment

```
./scripts/create-aws.sh
```

## For libvirtd deployment:

```
./scripts/create-libvirtd.sh
```
After this using nixops command directly is enough.