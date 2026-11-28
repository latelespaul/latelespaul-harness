# Passwords that an agent makes for a site

**Short answer**

Sometimes an agent must make a new account on a site, for example a careers portal. The user can
allow the agent to make that password itself. The agent makes a random password, stores it in the
macOS Keychain, and types it from there. The password never shows in chat, logs, files,
arguments or the environment.

**Where it fits**

`AGENTS.md` (Secrets) says where secrets live and that an agent never prints one. This file adds
one case: a secret that the agent makes itself. The typing step uses Eyes & Hands (the `eyes-hands`
skill).

```
 random bytes ──► password ──► security -i (stdin) ──► Keychain item <project>:site:<id>
                                                          │
                     security find-generic-password -w ◄──┘
                                   │ stdout, piped
                                   ▼
               JSON {"text":…} on stdin ──► eyeshands hands type … -  ──► focused field
```

**Step by step**

1. Get the user's approval for this kind of account first. Note it in the profile. If the user
   forbids typing passwords, stop here and follow "When the user forbids typing passwords" below.
2. Choose the Keychain service name, for example `myproject:site:examplejobs`.
3. Check that no item with that name exists. Never overwrite an existing item.
4. Make the password from the system random source and store it through `security -i` on stdin.
5. Type the password from the Keychain through a pipe into the typing tool.
6. Write the service name, never the value, in the profile's `secrets.md`.

Steps 3 and 4 in zsh (`print` is a shell builtin, so the password is in no process's arguments):

```zsh
svc="myproject:site:examplejobs"
if security find-generic-password -a "$USER" -s "$svc" >/dev/null 2>&1; then
  print -u2 "$svc exists; not overwriting"
else
  # make-password: start
  pw=
  for _ in {1..8}; do
    pw+=$(head -c 256 /dev/urandom | LC_ALL=C tr -dc 'A-Za-z0-9._%+=!?*@-')
    (( ${#pw} >= 20 )) && break
  done
  pw=${pw[1,20]}
  # make-password: end
  if (( ${#pw} != 20 )); then
    print -u2 "no password made; not storing"
  else
    print -r -- "add-generic-password -a \"$USER\" -s \"$svc\" -w \"$pw\"" \
      | perl -e 'alarm 20; exec @ARGV' security -i >/dev/null 2>&1
    security find-generic-password -a "$USER" -s "$svc" >/dev/null 2>&1 \
      || print -u2 "$svc not stored; stop"
  fi
  unset pw
fi
```

Each pass reads a fixed 256 bytes, so every command in the pipe ends by itself. Never feed `tr`
from `</dev/urandom` directly. Some callers ignore SIGPIPE, the signal for a closed pipe (Node,
some agent shells). Then `tr` does not stop after `head` exits. It runs at full processor load
until someone kills it. One pass almost always gives 20 characters; the loop covers a short pass.

If either error shows, stop. Do not use the account and do not report it as made.
A locked keychain makes `security -i` wait for an unlock prompt. The `perl` line stops it after
20 seconds, so the "not stored" error shows and the agent does not hang.

Step 5, into the field that has the focus (`paste: false` keeps the value off the clipboard). If the
lookup fails or gives an empty value, the python line stops with an error. It sends nothing to the
typing tool, so the tool types nothing:

```zsh
security find-generic-password -a "$USER" -s "$svc" -w \
  | python3 -c 'import json,sys; t=sys.stdin.read().rstrip("\n"); t or sys.exit("no password")
print(json.dumps({"text": t, "paste": False}))' \
  | eyeshands hands type --owner <owner> --target <target> -
```

**Terms**
- **Keychain item**: one stored secret in the macOS Keychain, found by its account and service name.
- **`security -i`**: the macOS `security` tool in interactive mode. It reads its commands from
  stdin, so a value in a command does not show in `ps`.
- **System random source**: `/dev/urandom`, a cryptographically secure random number generator.

**Worked example**

A site asks for a new account in the middle of a form. The agent checks
`myproject:site:examplejobs`, finds no item, and makes one. It types the password into both
password fields with step 5 and submits the form. It reports only "created
myproject:site:examplejobs". Later sign-ins use step 5 again.

**Warnings**
- This applies only to new accounts that the agent makes on sites that the user approved. It never
  applies to the user's own main accounts, such as an Apple Account (Apple ID), Google, Microsoft,
  a bank or email. Never reset or change those passwords. Resetting an Apple Account signs out all
  of the user's devices. Ask the user instead.
- Keep quotes, backslashes and spaces out of the character set. They break the `security -i` line.
  If a site refuses the password, change the length or the other characters, not that rule.
- Never pass the password as a command argument, in an environment variable or in a file. Never
  print it to check it. To check an item, run `security find-generic-password` without `-w`.

**When the user forbids typing passwords**

Some users allow no agent, script or bot to type or autofill any password (from the Keychain, the
environment or the browser). Then the steps above do not apply. Use this order for each site:

1. Sign in or sign up with the user's Google (or other single sign-on) account, when the site offers it.
   If the sign-on provider asks for its own password or a 2FA code, stop and go to step 3.
2. Reuse a session that is still signed in. Record when a session was last seen and last lost.
3. Otherwise, park the job as `needs_account` and type nothing. Put all parked jobs in one daily
   list for the user, grouped by site. Later runs retry them.

A sign-in page that shows on a site with a saved session means the site ended the session. Park the
job; do not type. Never treat a password box as a form question that the agent can answer.

**What to do next**

After an agent-made account works, add the service name to the profile's `secrets.md`.
