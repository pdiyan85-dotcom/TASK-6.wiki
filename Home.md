1 .password123, letmein, Summer2020 (common words / predictable)

Tr0ub4dor&3, P@55w0rd!Qw8# (leet/substitutions + symbols)

CorrectHorseBatteryStaple (long passphrase of dictionary words)

X9!v#7bQ&2sZ (random 12-char with symbols)

Secur3-P@ssphr4se-long (long, mixed)

abcd1234, 9vG$7!sK (short or partly mixed)

2 entropy_bits ≈ length × log2(pool_size) 

4 .Very weak: short, dictionary words or common sequences (e.g., password123, letmein, abcd1234) — they give very low entropy and are cracked almost instantly even with very slow attack rates.
 .Moderate: short but mixed (digits + symbols) helps, but length matters — a 8-character mixed password is still relatively vulnerable to high-speed offline attacks.
.Strong: long random strings (e.g., X9!v#7bQ&2sZ if truly random and >12 chars) or long passphrases of unpredictable words. The table shows crack-time estimates: short weak passwords are cracked in seconds; well-chosen long passphrases or random 12++ char strings can mean years → millennia for many attacker profiles.

5 Prefer length over complexity: a long passphrase of random/uncommon words (or a truly random 16+ character string) is easier to remember and often safer than a short complex password.

Aim for ~60+ bits of entropy for “strong” by the simple model — practical targets:

Random characters: 12–16+ mixed (longer if you want more safety).

Diceware-style passphrase (see below): 4–5 random diceware words → good entropy (5 words ≈ strong).

Use a password manager to generate and store unique, random passwords — don’t reuse passwords.

Enable multi-factor authentication (MFA) wherever possible.

Avoid common words, names, obvious substitutions (e.g., P@ssw0rd is still weak because it’s a known pattern).

Don’t reuse passwords across sites — credential stuffing attacks exploit reuse.
6 A password like CorrectHorseBatteryStaple looks long and thus scores high in a naive char-pool calculation — but because it’s composed of common dictionary words, real entropy is lower than the naive model predicts. For passphrases, estimate entropy by word-choice randomness (e.g., Diceware).

Random character strings of length ≥12 with multiple classes are good; 16+ is safer.

Small substitutions (o → 0, a → @) are commonly used and do not add nearly as much extra security as adding length or randomness.

If you must memorize, choose random uncommon words or a long memorable phrase and add separators/symbols and occasional digits.
7 Brute-force: tries every possible combination. Time grows exponentially with entropy; doubling entropy doubles the exponent — small increases in entropy dramatically increase time to crack.

Dictionary attack: tries words and common phrases first; extremely fast if you use common words or leaked patterns.

Credential stuffing: uses username/password pairs from breaches; works when people reuse passwords.

Rainbow tables: precomputed tables of hash→password for common passwords (mitigated by salting).

Phishing / social engineering: tricking users into revealing credentials — independent of password complexity.

Keyloggers / malware: capture inputs directly — complexity doesn't stop malware; device security matters.
Mitigations: unique random passwords, MFA, device hygiene, avoid reusing passwords, and blocklist common passwords on systems.

8 Entropy (in bits) ≈ length × log2(pool_size) in a character-random model — so increasing length or pool size multiplies the number of possibilities exponentially (each extra bit doubles the guesses required).

But that formula overestimates entropy for passwords built from dictionary words or predictable patterns — real entropy depends on how unpredictable the generator is.

Practical translation: add characters (longer) and make them unpredictable. A 16+ character random password or a 4–6 word truly random passphrase is usually much safer than a short “complex” password.


