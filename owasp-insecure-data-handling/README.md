# OWASP Top 10:2025 — Insecure Data Handling (Cryptographic Failures, Injection, Software/Data Integrity Failures)

🌐 **Language:** English | [العربية](README.ar.md)

> **Disclaimer:** This writeup documents a guided TryHackMe lab, done against intentionally vulnerable web apps provided by the room, in an isolated AttackBox environment. The room's flags and its exact question wording are intentionally not included.

---

## 1. Objective

Work through three OWASP Top 10:2025 categories that all come down to an application mishandling data it shouldn't trust:

1. **Cryptographic Failures** — break a "roll your own crypto" XOR cipher.
2. **Injection** — exploit a Server-Side Template Injection (SSTI) to read a file on the server.
3. **Insecure Deserialization** — craft a malicious Python `pickle` payload that runs code when deserialized.

## 2. Lab environment

| Item | Value |
|---|---|
| Platform | TryHackMe, in-browser AttackBox |
| Target apps | A "note sharing" web app (XOR lab, port 8001), an "Injection Showcase" app (SSTI, port 8000), and a terminal task for pickle |
| Tools | Browser-based lab UI, a Linux terminal on the AttackBox |

## 3. Part 1: Cryptographic Failures — weak XOR cipher

### 3.1 The vulnerability

Cryptographic failures happen when sensitive data isn't properly protected: no encryption, weak/outdated algorithms (MD5, SHA1, DES), exposed keys, or unprotected data in transit. A common root cause is an application "rolling its own cryptography" instead of using vetted, industry-standard libraries.

The lab app is a note-sharing service that encrypts three notes with a **weak, shared XOR cipher** using a short key.

![Encrypted notes](images/01-xor-encrypted-notes.png)

The app itself explained why this is weak:

- A **short key** (only 4 characters here) can be brute-forced quickly.
- XOR with a repeating key creates a **repeating pattern** in the ciphertext, which makes frequency analysis possible.
- There's **no authentication**, so you can't verify that a decryption attempt actually succeeded.
- **Homegrown crypto** lacks the guarantees of a proven, reviewed algorithm.

### 3.2 Recovering the key

The app gave a hint: the key is exactly 4 characters, contains both letters and numbers, and the first 3 characters are shown (`KEY_`), leaving one character to figure out. Entering the correct 4-character key decrypts all three notes at once, since they share the same key.

![Decrypted note with the recovered key](images/02-xor-decrypted-notes.png)

One of the decrypted notes was a plaintext secret explicitly marked as confidential and not to be shared outside authorized personnel — a good illustration of what "sensitive data isn't adequately protected" means in practice: once the single short key is found, every note protected by it is exposed at once.

### 3.3 Fix

> Use industry-standard encryption (**AES-256-GCM**) with proper key management. Never roll your own crypto.

## 4. Part 2: Injection — Server-Side Template Injection (SSTI)

### 4.1 The vulnerability

Injection happens when an application takes user input and passes it, unsanitized, into something that executes commands or queries — a database, a shell, a templating engine, or an API. SQL Injection is the classic example, but the same root cause (untrusted input reaching an interpreter) also covers command injection, AI prompt injection, and **Server-Side Template Injection (SSTI)**.

The practical app ("Injection Showcase") renders user-controlled input as a template. If the templating engine evaluates expressions in that input, an attacker can reach far more than just formatting — Python's Flask/Jinja2-style templates in particular expose internal objects (`request`, `config`) and built-in functions through attribute chains like `__globals__` and `__builtins__`.

### 4.2 Exploiting it

Payload submitted to the app:

```
{{ request.application.__globals__.__builtins__.open('flag.txt').read() }}
```

![SSTI payload and why it's vulnerable](images/03-ssti-payload.png)

Why this works, in the app's own words:

> User-controlled strings are evaluated as templates. Attackers can reach `config`, call Python builtins, or leverage objects to access host resources.

Breaking the payload down:
- `request.application` walks from the request object to the Flask application object.
- `__globals__` exposes the global namespace that object lives in.
- `__builtins__` reaches Python's built-in functions from inside that namespace.
- `open('flag.txt').read()` is then just a normal file read, using a builtin the attacker was never supposed to be able to call directly.

Rendering the payload executed on the server and returned the contents of a flag file, confirming full server-side code-adjacent execution from what looked like simple template input.

### 4.3 Fix

- Treat all user input as untrusted — never pass it directly into a template engine's render function.
- Use a sandboxed or logic-less templating mode that cannot access Python internals.
- For general injection, use prepared/parameterised statements for SQL, and safe APIs that never invoke a shell for OS commands.
- Validate and sanitise input, and enforce strict data types before processing.

## 5. Part 3: Insecure Deserialization — Python `pickle`

### 5.1 The vulnerability

Python's `pickle` module is not just a data format — deserializing a pickle can execute arbitrary code, because an object can define a `__reduce__` method that pickle calls during unpickling. If an application deserializes pickle data from an untrusted source, an attacker who controls that data controls what runs.

### 5.2 Building the malicious payload

```python
import base64
import pickle

class Malicious:
    def __reduce__(self):
        return (eval, ("open('flag.txt').read()",))

payload = pickle.dumps(Malicious())
encoded = base64.b64encode(payload).decode()
print(encoded)
```

![Crafting the malicious pickle payload](images/04-pickle-deserialization.png)

How it works:
- `__reduce__` tells `pickle` how to reconstruct the object. Instead of returning normal constructor arguments, it returns a callable (`eval`) and a tuple of arguments to call it with.
- When the application deserializes this payload, `pickle` calls `eval("open('flag.txt').read()")` on the attacker's behalf — not because the attacker had any code-execution access, but because deserialization itself does.
- The payload is base64-encoded so it can be transported as text (for example, submitted as a cookie, parameter, or form value) to the vulnerable application.

Submitting the encoded payload to the application's deserialization endpoint caused it to read and return the contents of the server's flag file.

### 5.3 Fix

- Never deserialize `pickle` (or similarly unsafe formats) from untrusted or user-controlled sources.
- Prefer safe, data-only serialization formats such as JSON for anything that crosses a trust boundary.
- If `pickle` is unavoidable, restrict it with signing/HMAC verification of the serialized data before deserializing, and consider sandboxing the deserialization process.

## 6. Key takeaways

1. All three categories share one root cause: **trusting data or input you shouldn't** — a hardcoded short key, a user-supplied template string, or an untrusted serialized object.
2. Weak crypto fails as a whole, not partially: breaking one short shared key exposed every note it protected.
3. SSTI payloads escalate through attribute chains (`__globals__`, `__builtins__`) that most developers don't expect template input to ever reach.
4. `pickle`'s `__reduce__` mechanism means deserialization can mean code execution — treat untrusted pickle data like untrusted code, because it is.
5. The fix in each case is the same pattern: use proven, standard tools (AES-256-GCM, parameterised queries/safe templating, JSON) instead of custom or unsafe handling of untrusted data.

## 7. Defensive recommendations

- **Crypto:** enforce key-management policy — no hardcoded or short keys; require AES-256-GCM (or equivalent) with proper key rotation.
- **Injection/SSTI:** run templating engines in sandboxed/logic-less mode where possible; monitor for template-syntax patterns (`{{ }}`, `${ }`) in user input fields that shouldn't contain them.
- **Deserialization:** block or alert on `pickle`-formatted data arriving from external or user-controlled sources; prefer JSON schemas with strict validation.
- **General:** input validation and allow-listing at every trust boundary, not just at the edge of the application.

### MITRE ATT&CK / OWASP mapping

| Issue | OWASP Top 10:2025 category | Related technique |
|---|---|---|
| Weak XOR cipher | A04:2025 — Cryptographic Failures | — |
| SSTI | A05:2025 — Injection | T1190 (Exploit Public-Facing Application) |
| Insecure deserialization | A08:2025 — Software or Data Integrity Failures | T1059 (Command and Scripting Interpreter) |

Note: in the OWASP Top 10:2021 edition (still widely referenced), these map to A02 (Cryptographic Failures) and A03 (Injection) respectively; the room itself labeled its injection task "A05", confirming it follows the 2025 numbering.

## 8. What I left out

The room's flags, the exact wording of its quiz questions, and the recovered 4th key character for the XOR lab.
