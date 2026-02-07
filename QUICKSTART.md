# Quick Start Guide

Get started with the Visma eAccounting API Skill in 5 minutes.

## Prerequisites

- Node.js installed (v14 or later)
- Visma eAccounting account (or sandbox account)
- API credentials from Visma (client_id and client_secret)

## 1. Get API Credentials

1. Contact Visma to request API access: **eaccountingapi@visma.com**
2. Register your application at https://developer.vismaonline.com
3. Receive your `client_id` and `client_secret`
4. Set up a redirect URI for OAuth callbacks

## 2. Set Up Sandbox Environment

For testing (highly recommended):

1. Go to https://eaccounting-sandbox.test.vismaonline.com
2. Create a test company
3. Complete the startup guide (required for API access)
4. Use sandbox API URL: `https://eaccountingapi-sandbox.test.vismaonline.com/v2`

## 3. Install This Skill

### For Claude.ai or Claude Desktop:

```bash
# Extract the skill
tar -xzf visma-eaccounting-skill.tar.gz

# Copy to user skills directory (if available)
mkdir -p /mnt/skills/user/visma-eaccounting
cp visma-eaccounting-skill/SKILL.md /mnt/skills/user/visma-eaccounting/
```

### For Manual Reference:

Just keep the `SKILL.md` file accessible and reference it when building your integration.

## 4. First API Call - Get an Access Token

Create a file `get-token.js`:

```javascript
const fetch = require('node-fetch');

const CLIENT_ID = 'your-client-id';
const CLIENT_SECRET = 'your-client-secret';
const REDIRECT_URI = 'http://localhost:3000/callback';

// Step 1: Generate authorization URL (user visits this)
function getAuthorizationUrl() {
  const params = new URLSearchParams({
    client_id: CLIENT_ID,
    redirect_uri: REDIRECT_URI,
    scope: 'ea:api ea:sales ea:accounting offline_access',
    response_type: 'code',
    state: Math.random().toString(36),
    prompt: 'select_account'
  });
  
  console.log('Visit this URL:');
  console.log(`https://identity.vismaonline.com/connect/authorize?${params}`);
}

// Step 2: Exchange authorization code for tokens
async function exchangeCodeForToken(authCode) {
  const auth = Buffer.from(`${CLIENT_ID}:${CLIENT_SECRET}`).toString('base64');
  
  const response = await fetch('https://identity.vismaonline.com/connect/token', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/x-www-form-urlencoded',
      'Authorization': `Basic ${auth}`
    },
    body: new URLSearchParams({
      grant_type: 'authorization_code',
      code: authCode,
      redirect_uri: REDIRECT_URI
    })
  });
  
  const tokens = await response.json();
  console.log('Access Token:', tokens.access_token);
  console.log('Refresh Token:', tokens.refresh_token);
  console.log('Expires in:', tokens.expires_in, 'seconds');
  
  return tokens;
}

// Run the authorization flow
getAuthorizationUrl();

// After user authorizes and you receive the code, call:
// exchangeCodeForToken('your-authorization-code');
```

## 5. Make Your First API Request

Create a file `test-api.js`:

```javascript
const fetch = require('node-fetch');

const ACCESS_TOKEN = 'your-access-token';
const BASE_URL = 'https://eaccountingapi-sandbox.test.vismaonline.com/v2';

async function getCustomers() {
  const response = await fetch(`${BASE_URL}/customers`, {
    headers: {
      'Authorization': `Bearer ${ACCESS_TOKEN}`
    }
  });
  
  if (!response.ok) {
    throw new Error(`API Error: ${response.statusText}`);
  }
  
  const customers = await response.json();
  console.log('Customers:', JSON.stringify(customers, null, 2));
}

getCustomers().catch(console.error);
```

Run it:
```bash
node test-api.js
```

## 6. Use the Skill with Claude

Once the skill is installed, ask Claude:

```
"Show me how to create an invoice in Visma eAccounting"

"Help me upload a receipt and create a supplier invoice"

"How do I handle OAuth token refresh in my Visma integration?"
```

Claude will automatically use this skill to provide accurate, production-ready code!

## Common First-Time Issues

### "Startup guide not completed"
**Solution:** Log into eAccounting web interface and complete the setup wizard.

### "Cannot select company during OAuth"
**Solution:** In eAccounting settings, remove default company (click the star icon).

### "Invalid client credentials"
**Solution:** Verify your client_id and client_secret are correct and properly Base64 encoded.

### "Token expired" (401 error)
**Solution:** Implement token refresh (see SKILL.md for complete example).

## Next Steps

1. **Read SKILL.md** - Complete documentation with all API operations
2. **Test in sandbox** - Always test before using production API
3. **Check evals/** - Review test cases for common scenarios
4. **Join community** - Visma Community forums for support

## Resources

- **Skill Documentation**: See [README.md](README.md)
- **Full API Reference**: [SKILL.md](SKILL.md)
- **Test Cases**: [evals/evals.json](evals/evals.json)
- **Official Docs**: https://eaccountingapi.vismaonline.com/scalar/v2
- **Community**: https://community.visma.com/t5/Visma-eAccounting-API/ct-p/IN_MA_eAccountingAPI

## Getting Help

- **Visma API Support**: eaccountingapi@visma.com
- **Community Forums**: Post questions in Visma Community
- **Skill Issues**: See [CONTRIBUTING.md](CONTRIBUTING.md)

---

**Happy coding! 🚀**

Remember: Always test in sandbox first, handle errors gracefully, and never commit credentials to version control!
