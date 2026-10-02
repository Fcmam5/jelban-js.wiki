# Allow only a set of email addresses

```typescript
import { Jelban } from 'jelban.js';


const jelban = new Jelban({ allowDomains: ['univ-oran1.dz', 'univ-usto.dz'] });

// Now if we verify this email address:
jelban.isValid('hamid@tirigou.de');
// it throws:    Invalid email address "hamid@tirigou.de", rules: ["IsAllowedDomainValidator"]

// We can also choose not to throw, and return a boolean instead
console.log(jelban.isValid('hamid@tirigou.de', false)); // false
```

# Exclude temporary email addresses

By default, Jelban excludes temporary email addresses. Their domains are hardcoded in [src/lib/validators/temporary-email-domains.ts](https://github.com/Fcmam5/jelban-js/blob/develop/src/lib/validators/temporary-email-domains.ts). **PLEASE FEEL FREE TO ADD MORE ** ❗ 

```typescript
import { Jelban } from 'jelban.js';

const jelban = new Jelban();
jelban.isValid('2e9701884f@boxomail.live');

// Throws: Invalid email address "2e9701884f@boxomail.live", rules: ["IsExcludedDomainValidator"]
```

# Exclude your own list of domains

```typescript
const jelban = new Jelban({ excludeDomains: ['spam.example'] });

jelban.isValid('a@spam.example', false); // false
jelban.isValid('a@mail.spam.example', false); // false, subdomains are excluded too
```

Domains are matched case-insensitively. The same goes for the disposable list: `foo.10minutemail.com` is blocked because `10minutemail.com` is.

# Check if an address is disposable

```typescript
import { isDisposable } from 'jelban.js';

isDisposable('kavi@boxomail.live'); // true
isDisposable('alice@gmail.com'); // false
```

It throws a `TypeError` for non-string input.

# Normalize addresses (deduplicate accounts)

```typescript
import { normalize } from 'jelban.js';

normalize('John.Doe+news@Gmail.com'); // 'johndoe@gmail.com'
normalize('jane+work@hotmail.fr'); // 'jane@hotmail.fr'
normalize('Someone@Example.COM'); // 'someone@example.com' (other domains are only trimmed and lowercased)
```

Keep the address as the user typed it as well, see [README#issue-1](https://github.com/Fcmam5/jelban-js#issue-1).

# Use the raw list of disposable domains

```typescript
import { temporaryEmailDomains } from 'jelban.js/domains';
```

The list is frozen (read-only).

# Validate syntax first

Jelban does not validate email syntax, on purpose: use your favourite validation library or regex first, then pass the address to Jelban. See [README#issue-2](https://github.com/Fcmam5/jelban-js#issue-2). `isValid()` always rejects non-string input and addresses over 254 characters.

# ESM and CommonJS

Since 1.1 both work:

```typescript
import { Jelban } from 'jelban.js';
// or
const { Jelban } = require('jelban.js');
```

