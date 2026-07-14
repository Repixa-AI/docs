# Repixa Documentation

This repository contains the official documentation for [Repixa](https://repixa.io).

Repixa is an autonomous AI demo شلثرف that delivers live product demos by navigating the real product interface, explaining features, answering prospect questions, and qualifying leads in real time.

## Documentation

The published documentation is available at:

[docs.repixa.ai](https://docs.repixa.io)

## Local development

Install the Mintlify CLI:

```bash
npm install -g mint
```

Run the documentation locally from the directory containing `docs.json`:

```bash
mint dev
```

The local preview will be available at:

```text
http://localhost:3000
```

## Making changes

1. Create a new branch.
2. Update or add the relevant documentation pages.
3. Preview the changes locally using `mint dev`.
4. Open a pull request.
5. Merge the pull request into `main`.

Changes pushed to the `main` branch are automatically deployed through the Mintlify GitHub integration.

## Repository structure

```text
.
├── docs.json          # Mintlify configuration and navigation
├── images/            # Documentation images and assets
├── logo/              # Brand logos
└── *.mdx              # Documentation pages
```

The exact structure may evolve as the documentation expands.

## Troubleshooting

Update the Mintlify CLI:

```bash
mint update
```

If a page returns a `404`, confirm that:

- The page exists in the repository.
- Its path is correctly included in `docs.json`.
- The development server is running from the directory containing `docs.json`.

## Resources

- [Repixa website](https://repixa.io)
- [Repixa documentation](https://docs.repixa.io)
- [Mintlify documentation](https://mintlify.com/docs)

## License

Copyright © Repixa Inc. All rights reserved.
