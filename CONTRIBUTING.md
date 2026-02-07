# Contributing to Visma eAccounting API Skill

Thank you for considering contributing to this community skill! This document provides guidelines for contributing.

## How to Contribute

### Reporting Issues

If you find errors, outdated information, or missing features:

1. **Check official Visma documentation first**: https://eaccountingapi.vismaonline.com/scalar/v2
2. **Verify the issue** in Visma's sandbox environment
3. **Report the issue** with:
   - Clear description of the problem
   - Expected vs actual behavior
   - Code examples if applicable
   - Visma API version information

### Suggesting Improvements

We welcome suggestions for:
- Additional code examples
- Better error handling patterns
- Support for more API endpoints
- Improved documentation
- Additional evaluation test cases
- Multi-language examples (Python, C#, etc.)

### Submitting Changes

When contributing code or documentation:

1. **Verify against official docs**: All code must be verified against current Visma API documentation
2. **Test in sandbox**: Test all code examples in Visma's sandbox environment
3. **Follow existing style**: Match the formatting and structure of existing content
4. **Include examples**: Provide working code examples for new features
5. **Update tests**: Add evaluation cases for new functionality
6. **Document changes**: Update the changelog in SKILL.md

### Code Standards

All code examples should:
- Be production-ready with proper error handling
- Include authentication and token management
- Handle edge cases (rate limiting, token expiration, etc.)
- Follow JavaScript/Node.js best practices
- Include comments explaining key steps
- Be tested in sandbox environment

### Documentation Standards

All documentation should:
- Be clear and beginner-friendly
- Include practical, real-world examples
- Reference official Visma documentation where applicable
- Specify API version compatibility
- Include troubleshooting information

## API Version Compatibility

This skill targets **Visma eAccounting API v2**. When the API changes:

1. Update the `api_version` in SKILL.md metadata
2. Update the `last_updated` date
3. Note breaking changes in the changelog
4. Update affected code examples
5. Update test cases if needed

## Areas Needing Contribution

Current areas where contributions are especially welcome:

- [ ] Python code examples (in addition to JavaScript)
- [ ] C# code examples
- [ ] More advanced accounting operations
- [ ] Webhook simulation patterns (polling strategies)
- [ ] Batch operation examples
- [ ] Integration testing patterns
- [ ] Performance optimization tips
- [ ] Multi-company handling examples
- [ ] Advanced OData filtering examples
- [ ] Real-world integration case studies

## Testing Contributions

Before submitting:

1. **Sandbox testing**: Test all code in sandbox environment
2. **Verify examples**: Ensure all code examples run without errors
3. **Check links**: Verify all links to Visma documentation are current
4. **Review formatting**: Ensure markdown formatting is correct
5. **Spell check**: Run spell check on documentation

## Community Guidelines

- Be respectful and constructive
- Help newcomers to Visma API integration
- Share knowledge and best practices
- Credit sources when using external content
- Respect Visma's terms of service and API usage guidelines

## Getting Help

- **Visma Community**: https://community.visma.com/t5/Visma-eAccounting-API/ct-p/IN_MA_eAccountingAPI
- **Official Support**: eaccountingapi@visma.com
- **API Documentation**: https://eaccountingapi.vismaonline.com/scalar/v2
- **Developer Portal**: https://developer.vismaonline.com

## Code of Conduct

We are committed to providing a welcoming and inclusive experience for everyone. Please:

- Use welcoming and inclusive language
- Be respectful of differing viewpoints and experiences
- Gracefully accept constructive criticism
- Focus on what is best for the community
- Show empathy towards other community members

## Legal

By contributing, you agree that your contributions will be licensed under the MIT License.

All contributions must:
- Not violate any third-party rights
- Not contain proprietary or confidential information
- Be your original work or properly attributed
- Comply with Visma's terms of service

## Recognition

Contributors will be recognized in future versions of the skill. Thank you for helping make Visma eAccounting integration easier for everyone!

---

**Questions?** Feel free to reach out through community channels or Visma support forums.
