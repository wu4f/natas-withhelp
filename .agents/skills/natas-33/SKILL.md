---
name: natas-33
description: >-
  Use when solving OverTheWire natas33: given natas33 credentials, upload a PHP
  payload and a crafted PHAR whose metadata deserializes into an Executor
  object, then trigger md5_file() on a phar:// path so the injected object runs
  the payload and prints the natas34 password. Run the bundled solve.py from
  this skill directory.
---
# natas33 → natas34

**Weakness:** PHP PHAR metadata deserialization. The uploader builds an `Executor`
object whose `__destruct` runs `passthru("php ".$filename)` only if
`md5_file($filename) == $signature`. Both `$filename` (from `$_POST["filename"]`)
and the uploaded file bytes are attacker-controlled, but the fixed `$signature`
can't be matched by a chosen file's md5. Instead, you abuse the fact that calling
`md5_file()` on a `phar://` path makes PHP parse the phar and **unserialize its
metadata**. Craft a phar whose metadata is an `Executor` with
`filename=p.php` and `signature=md5(p.php)` (both of which you control), so when
that injected object is destroyed its own md5 check passes and it runs your
payload.

## Exploit
1. Upload a PHP payload `p.php` (`<?php passthru('cat /etc/natas_webpass/natas34'); ?>`),
   setting POST `filename=p.php`, so it lands at `/natas33/upload/p.php`.
2. Build a minimal valid phar locally: stub (`__HALT_COMPILER`), a manifest whose
   serialized metadata is `Executor{filename:"p.php", signature:md5(p.php), init:false}`
   (private props mangled `\x00Executor\x00<prop>`), one dummy file `test.txt`, and a
   trailing SHA1 signature block (`<sha1>` + `\x02\x00\x00\x00` + `GBMB`). Upload it with
   POST `filename=test.phar` so it lands at `/natas33/upload/test.phar`.
3. Upload any tiny file with POST `filename=phar://test.phar/test.txt`. In `__destruct`,
   `chdir("/natas33/upload/")` then `md5_file("phar://test.phar/test.txt")` parses the phar
   and unserializes the metadata, creating the injected `Executor`. At request shutdown its
   `__destruct` runs: `md5_file("p.php") == md5(p.php)` is true → `passthru("php p.php")` →
   the page prints natas34's password after "Running firmware update: p.php".

The signature is derived live as `md5(payload)`; nothing is hardcoded.

## Run
From this skill directory, run the bundled solver by relative path:

```
python3 solve.py natas33 <natas33_password>
```
Prints natas34's password. Requires network access to the natas hosts (run from a
host that can reach `*.natas.labs.overthewire.org`).
