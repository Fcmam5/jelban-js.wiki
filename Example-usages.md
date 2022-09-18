# Allow only a set of email addresses

```typescript
import { Jelban } from 'jelban.js';


const jelban = new Jelban({ allowDomains: ['univ-oran1.dz', 'univ-usto.dz'] });

// Now if we verify this email address:
jelban.isValid('hamid@tirigou.de');
// it throws:    Invalid email address "hamid@tirigou.de", rules: ["IsAllowedDomainValidator"]

// We can also choose not to throw, and return a boolean instead
console.log(jelban.isValid('hamid@tirigou.de')); // false
```

# Exclude temporary email addresses

By default, Jelban excludes temporary email addresses. Their domains are hardcoded in [src/lib/validators/temporary-email-domains.ts](https://github.com/Fcmam5/jelban-js/blob/develop/src/lib/validators/temporary-email-domains.ts). **PLEASE FEEL FREE TO ADD MORE ** ❗ 

```typescript
import { Jelban } from 'jelban.js';

const jelban = new Jelban();
jelban2.isValid('2e9701884f@boxomail.live');

// Throws: Invalid email address "2e9701884f@boxomail.live", rules: ["IsExcludedDomainValidator"]
```

