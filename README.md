# crypto

Hash and token helpers over sha256/md5 and seeded random.

Official HTPL gadget. Version 0.1.1.

## Install

```sh
htpl pm install crypto
htpl pm install crypto@0.1.1
```

## Usage

```html
<import src="gadgets/crypto/gadget.htpl" />
```

## API

- `sha256_hex(s: string) -> string`
- `md5_hex(s: string) -> string`
- `keyed_hash(key: string, msg: string) -> string`
- `random_token(n: number) -> string`

## Notes from the source

crypto 0.1.1 - convenience wrappers over the sha256 / md5 /
      hmac_sha256 / random builtins (SPEC §17.2, §17.3).
      Public API:
        sha256_hex(s) -> string
          Hex SHA-256 digest of s.
        md5_hex(s) -> string
          Hex MD5 digest of s.
        keyed_hash(key, msg) -> string
          hmac_sha256(key, msg) - real HMAC-SHA256 (RFC 4231),
          lowercase hex. Deterministic; differs from the plain
          sha256 of msg.
        random_token(n) -> string
          n lowercase hex characters (0-9a-f) drawn from random().
          n must be >= 0 (n == 0 returns '').
      Behaviour change 2026-11-22 (limits-clearing): keyed_hash
      used to be sha256(key + ":" + msg) and was explicitly NOT
      HMAC (the language had no HMAC builtin). The new
      hmac_sha256 builtin makes it real HMAC-SHA256; the name and
      signature are unchanged, the outputs changed.
      HONESTY - read before relying on these for security:
        random_token is NOT cryptographically secure: it draws from
        random(), which is deterministic after random_seed() and is
        platform-random (not CSPRNG) before any seed. Do not use it
        for secrets, session tokens, or anything an attacker must
        not be able to predict.

## License

MITNC-1.0. See [LICENSE](LICENSE).
