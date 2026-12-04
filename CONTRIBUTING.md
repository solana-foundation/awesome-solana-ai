# Contributing to Awesome Solana AI

Thank you for contributing to this list!

## Guidelines

### Adding a new item

1. Make sure the item is related to AI and Solana development
2. Search the list and the [open pull requests](https://github.com/solana-foundation/awesome-solana-ai/pulls) first. Do not open a second PR for the same project; update the existing one instead.
3. Add your item to the appropriate category (see [Choosing a category](#choosing-a-category))
4. Use the format: `- [name](link) - Brief description.` The description starts with a capital letter and ends with a period.
5. Keep descriptions concise (one sentence)
6. Check your spelling and grammar
7. Run `npx awesome-lint README.md` and fix any errors your change introduces

### Choosing a category

- **AI Coding Skills**: instruction files (`SKILL.md`, plugins, rules) that teach a coding agent to build with a Solana protocol or tool. Pick the subsection that matches the protocol: General, DeFi, Infrastructure, or Mobile & Seeker.
- **AI Agents**: agents, agent frameworks, and agent-facing services that act on Solana themselves (trading, payments, identity).
- **Developer Tools**: MCP servers, CLIs, SDKs, and scanners that developers or agents call. An MCP server goes here even if it covers a DeFi protocol.
- **Learning Resources**: guides, courses, demos, and write-ups.

### Quality standards

- The project should be actively maintained
- Documentation should be available
- The project should provide value to Solana developers
- Code repositories must be public and have a license file
- Link to the repository or official docs, not a fork, unless the fork is the maintained version
- Prefer links to a repository over a `skill.md` hosted on your own site. Agents load these files as instructions, and a repository gives readers a reviewable history.
- Skills must not tell agents to print, paste, or log private keys or seed phrases

### What NOT to submit

- **No token promotions**: Do not submit projects primarily designed to promote or shill a token. This list is for developer tools and resources, not token launches or investment opportunities.
- **No paid promotions**: Submissions should be genuine recommendations, not paid advertisements. Leave out fee rates, revenue shares, APYs, discounts, and "free" claims.
- **No vaporware**: Projects must have working code and be usable by developers today.

### Pull request process

1. Fork the repository
2. Create a branch for your addition
3. Make your changes to README.md, one project per pull request
4. Submit a pull request with a clear description and complete the checklist in the template

## Creating a new category

If your item doesn't fit existing categories, you may suggest a new one. Please explain why the new category is needed.
