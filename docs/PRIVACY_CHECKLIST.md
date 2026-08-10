# Privacy Checklist

Use this before publishing the repository, sharing it outside your team, or
adding a new substantial memory entry.

- [ ] No passwords, API keys, tokens, cookies, or `.env` values.
- [ ] No customer names, personal data, private support conversations, or
      unredacted production logs.
- [ ] No private repository links, local machine paths, internal hostnames, or
      security-sensitive architecture details.
- [ ] Examples use fictional names, dates, projects, and identifiers.
- [ ] Handoffs describe work at the right level without reproducing source code
      or incident data unnecessarily.
- [ ] Any external links are intended to be public.
- [ ] `scripts/validate-memory` passes.
- [ ] A human has reviewed the final diff before publishing.

If the answer to any item is no, fix it before sharing.
