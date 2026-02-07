# Visma eAccounting API Skill

> ⚠️ **COMMUNITY SKILL - NOT OFFICIAL VISMA DOCUMENTATION**
> 
> This is a community-created skill based on public Visma eAccounting API documentation.
> Always verify code against [official Visma documentation](https://eaccountingapi.vismaonline.com/scalar/v2) before production use.

**Version:** 1.0.0  
**API Compatibility:** Visma eAccounting API v2 (as of February 2026)  
**License:** MIT  
**Status:** Community-maintained

A comprehensive skill for integrating with the Visma eAccounting API, covering authentication, invoicing, customer management, receipt uploads, and bookkeeping operations.

## What This Skill Does

This skill helps Claude provide accurate, production-ready code and guidance for:

- **OAuth 2.0 Authentication** - Complete token management workflow
- **Invoice Management** - Create, send, credit, and void invoices
- **Customer & Supplier Management** - CRUD operations for contacts
- **Receipt Upload** - File attachments and Visma Scanner integration
- **Accounting Operations** - Vouchers, ledger items, fiscal year management
- **Error Handling** - Robust patterns for token expiration, rate limiting, etc.

## Installation

### Option 1: User Skills Directory (Recommended)
If you want this skill to be automatically available in Claude:

```bash
# Copy the SKILL.md to your user skills directory
cp SKILL.md /mnt/skills/user/visma-eaccounting/SKILL.md
```

### Option 2: Manual Usage
Simply provide the SKILL.md content to Claude when working on Visma integrations.

## Usage

Once installed, Claude will automatically use this skill when you:

- Mention "Visma", "eAccounting", or "eEkonomi"
- Ask about invoice creation or management
- Discuss receipt scanning or document upload
- Need help with OAuth authentication for Visma
- Want to manage customers, suppliers, or articles
- Ask about bookkeeping automation

### Example Prompts

```
"Show me how to create and send an invoice using Visma eAccounting API"

"I need to upload receipts from Visma Scanner and create supplier invoices"

"Help me set up OAuth 2.0 authentication for Visma eAccounting in Node.js"

"How do I search for customers and create invoices for them programmatically?"

"Show me how to handle token expiration errors in my Visma integration"
```

## Skill Features

### Authentication
- Complete OAuth 2.0 authorization code flow
- Token refresh implementation
- Secure token storage patterns
- Scope management (ea:api, ea:sales, ea:purchase, ea:accounting)

### Invoice Operations
- Create invoice drafts
- Convert drafts to invoices
- Send invoices via email
- Credit notes (partial refunds)
- Void invoices
- PDF generation and download
- Attachment management

### Receipt & Document Management
- File upload endpoint
- Attachment to invoices/vouchers
- Visma Scanner integration patterns
- Multi-format support (images, PDFs)

### Customer & Supplier Management
- Create, read, update customers
- Search and filter with OData
- Supplier management
- VAT number handling

### Advanced Features
- Customer ledger items
- Voucher creation
- Fiscal year operations
- Opening balance updates
- Article/product management

## Testing the Skill

Evaluation test cases are provided in `evals/evals.json`. These test cases cover:

1. Invoice creation and sending
2. Receipt upload workflow
3. OAuth authentication setup
4. Customer management
5. Error handling
6. Credit note creation
7. Customer search/filtering
8. Article creation

To run evaluations, you can use the skill-creator:

```
"Run evals on the Visma eAccounting skill"
```

## API Endpoints Reference

The skill includes quick reference tables for:

- Customer operations (`/customers`)
- Invoice operations (`/customerinvoices`, `/customerinvoicedrafts`)
- File operations (`/files`, `/salesdocumentattachments`)
- Supplier operations (`/suppliers`, `/supplierinvoices`)
- Accounting operations (`/vouchers`, `/fiscalyears`)
- Article operations (`/articles`)

## Environment Configuration

The skill covers both:
- **Production**: `https://eaccountingapi.vismaonline.com/v2`
- **Sandbox**: `https://eaccountingapi-sandbox.test.vismaonline.com/v2`

Always test in sandbox first!

## Best Practices Included

- Token management and automatic refresh
- Error handling and retry logic
- Rate limiting (429 errors)
- Exponential backoff
- Validation before API calls
- Secure credential storage
- OData query optimization
- File upload patterns

## Code Examples

The skill provides complete, working code examples in JavaScript/Node.js for:

- OAuth flow implementation
- Token refresh mechanisms
- Invoice workflows (draft → send)
- Receipt upload and attachment
- Customer CRUD operations
- Error handling patterns
- Complete integration classes

## Common Issues & Solutions

The skill includes troubleshooting for:
- "Startup guide not completed" error
- Company selection during OAuth
- Token expiration handling
- Rate limiting
- PDF URL format changes

## Resources

- API Documentation: https://eaccountingapi.vismaonline.com/scalar/v2
- Developer Portal: https://developer.vismaonline.com
- Community: https://community.visma.com/t5/Visma-eAccounting-API/ct-p/IN_MA_eAccountingAPI

## Support

For issues with the skill itself, please provide:
- The prompt you used
- What Claude generated
- What you expected instead

For Visma API issues, contact: eaccountingapi@visma.com

## License

This skill is provided as-is for integration development purposes.

**MIT License** - See [LICENSE](LICENSE) file for details.

## Contributing

Contributions are welcome! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

Areas where contributions are especially needed:
- Python and C# code examples
- Advanced accounting operations
- More evaluation test cases
- Real-world integration examples
- Performance optimization tips

## Disclaimers

### Not Official Documentation
This skill is community-created and not officially endorsed by Visma. Always refer to [official Visma API documentation](https://eaccountingapi.vismaonline.com/scalar/v2) for authoritative information.

### No Warranty
This skill is provided "as-is" without warranties. Test thoroughly in sandbox before production use.

### Security
- Never commit credentials to version control
- Use environment variables for sensitive data
- Follow Visma's security best practices
- Test in sandbox environment first

### API Changes
The Visma API may change. This skill was last updated February 2026 for API v2. Always verify against current documentation.

## Support

- **Official Visma Support**: eaccountingapi@visma.com
- **Community Forum**: https://community.visma.com/t5/Visma-eAccounting-API/ct-p/IN_MA_eAccountingAPI
- **API Documentation**: https://eaccountingapi.vismaonline.com/scalar/v2
- **Developer Portal**: https://developer.vismaonline.com

## Sharing This Skill

This skill is open source (MIT License). You're welcome to:
- Share it with other developers
- Use it in your projects
- Modify it for your needs
- Contribute improvements back to the community
- Post it on forums, blogs, or documentation sites

Please maintain attribution and the MIT license when sharing.

---

**Created**: February 2026  
**API Version**: v2  
**Language**: JavaScript/Node.js  
**Covers**: Authentication, Invoicing, Customers, Suppliers, Receipts, Accounting  
**Status**: Community-maintained
