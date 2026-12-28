---
title: An offline root CA on a YubiKey
description: Create a root CA whose private key is generated on a YubiKey, sign an intermediate CSR for OpenBao or Vault, and publish a CRL, with one command-line tool for Windows and Linux.
---

[yubica](https://github.com/SvarogLab/yubica) keeps a root CA on a YubiKey. The device generates the key and never
gives it out. The tool signs certificate requests and revocation lists with it, on a machine that needs no network.

It does this without OpenSSL configuration files or a PKCS#11 module.

## Before you start

- A YubiKey with a free PIV slot. The default is `9c`.
- The binary for your system from the [releases](https://github.com/SvarogLab/yubica/releases). On Linux, also the
  `libpcsclite1` and `pcscd` packages.
- A PIN and a management key of your own. `init-ca` refuses the factory ones.
- A management key of type 3DES. YubiKeys with firmware 5.7 or later come with AES-192, which yubica doesn't support
  yet. `ykman` sets a new key of the right type:

  ```bash
  ykman piv access change-management-key -a tdes -n <new-key-hex>
  ```

## Create the root

Pass the secrets through the environment, so they stay out of the shell history:

```bash
read -rs YUBICA_PIN && export YUBICA_PIN
read -rs YUBICA_MGM_KEY_HEX && export YUBICA_MGM_KEY_HEX

yubica list-keys
yubica init-ca --serial 12345678 --valid-years 20
yubica get-ca --serial 12345678 --iopath . --filename root
```

`init-ca` makes a P-384 key that asks for the PIN and a touch every time it signs. `get-ca` writes the certificate to
`root.crt`.

## Sign an intermediate

Generate the intermediate's key and request where it will be used, for example inside OpenBao or Vault. Put the
request next to you as `intermediate.csr`:

```bash
yubica sign-csr --serial 12345678 --ca --crl-url http://ca.example.com/root.crl --iopath . --filename intermediate
```

The result is `intermediate.crt`. The `--ca` flag is your decision as the signer. Without it, yubica refuses a request
that asks to be a CA.

## Revoke

List the serial numbers in a file, with an optional date and reason:

```text
1A2B3C4D5E,2026-01-15,key-compromise
```

```bash
yubica gen-crl --serial 12345678 --revoked revoked.txt --crl-number 1 --iopath . --filename root
```

Publish `root.crl` at the address you gave in `--crl-url`. The list is valid for 30 days unless you set
`--next-update-days`.

## What it doesn't do

- No RSA, only P-256 and P-384.
- No record of what it issued. Keep the serial numbers yourself.
- No backup of the root key. It exists on one device, so plan for losing it.
- No certificate requests over the network. For that, use the intermediate in OpenBao, Vault or step-ca.
