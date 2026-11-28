# flagtrail transparency log

[flagtrail](https://github.com/Ayush-e4/flagtrail) keeps a tamper-evident
record of a self-hosted Flagsmith: every flag change, and what every customer
was actually served, in an append-only Merkle log that signs a checkpoint of
its whole history every few seconds.

This repository publishes those checkpoints, the way Certificate Transparency
publishes the web's certificates, so anyone can check that the log only ever
grew and nobody rewrote it:

- `checkpoints/<size>.txt`: each signed checkpoint (C2SP signed-note, Ed25519);
- `log.json`: the log's name, its public key, and every checkpoint with the
  Merkle consistency proof that it extends the one before (RFC 9162).

**Check it yourself:** open [the verify page](https://ayush-e4.github.io/flagtrail-checkpoints/).
It re-checks every signature and every proof in your browser with flagtrail's
own verifier (`flagtrail.js`), and trusts nothing from this repository or the
server that made the log. Or, with flagtrail installed:

```sh
flagtrail witness --url <the log's server> --state my.witness
```

Every commit is made by `scripts/publish_checkpoints.py`, which refuses to
publish a checkpoint that doesn't verify against the pinned key or doesn't
extend the last one: a rollback or rewrite would stop the log here, in public.

This log comes from flagtrail's demo stack, whose companies (Coppervale,
Pinewick) and people are fictional. Its checkpoints contain only hashes, sizes
and signatures: nothing about any flag or customer.
