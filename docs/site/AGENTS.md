# Keep the public Icarus docs current

Read this before changing the product or its public documentation. Follow this
repository's ownership, review, privacy and release rules. Work on your assigned
branch and include the docs with the change. If your scope prevents a needed
edit, give the maintainer the exact file and proposed wording.

## Before you finish a change

1. Read `docs/site/icarus.yml` and every affected page it lists. Check the
   actual implementation, tests and change history. On the first pass, fill in
   missing **verified** details about the project, including earlier features
   the starter page omits. Use the existing project guides as sources.
2. Update the overview for visitors. Explain who the project helps, what works
   today and how to try it. Keep prerequisites, installation, examples, settings,
   limitations, privacy, fixes and breaking changes accurate wherever they apply.
   Remove stale steps and label planned features clearly.
3. Update the project card in `docs/site/icarus.yml`. Use a one-sentence
   `tagline`, a verified `status` and up to six concise `highlights`.
   Keep the project's order, exclusions and visibility decisions intact.
4. For a new guide, write a public Markdown file such as
   `docs/site/setup.md` and add a record to the existing `pages` list:

   ```yaml
   - title: Setup
     file: docs/site/setup.md
   ```

   Use repository-relative paths, unique titles and at most 20 pages. Prefer
   updating a listed file to copying it. Link between guides using relative
   Markdown links. Keep this handoff and internal work notes out of the list.
5. Check each listed file exists with the exact spelling and case. Test the
   changed steps when possible. Review the diff for private data. In your
   handoff, name the pages changed, evidence checked and anything unverified.
   If the change has no public impact, say why in your handoff.

Private repositories stay off the public site. Preserve the hidden setting
unless publication has been approved. The site reads the default branch of
public projects automatically. Anyone can read what you
publish. Use fictional examples. Keep keys, private URLs, user records, device
identifiers, coordinates, logs and internal conversations out of the feed.
Never invent capabilities, measurements, release dates or test results.
