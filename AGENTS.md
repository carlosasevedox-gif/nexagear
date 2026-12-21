# AGENTS.md

This public repository is NexaGear: a replica, in pure HTML and CSS with no JavaScript, of a shop site first drawn in
Figma (see `README.md`). Anything committed here is public. This file tells Codex how to review pull requests here
(added 21/12/2026). Write every review comment in English.

## Code Review Rules

Flag a finding as P0 or P1 only when it is a serious, real risk from the lists below; anything else is a short
suggestion and never blocks. A review approves nothing: Carlos merges.

### Blocks: the project stays what it is

- Any `<script>` tag, inline event handler (`onclick` and the like) or JavaScript file. The project is pure HTML and
  CSS on purpose.
- A dependency, framework or build step that the site needs to open: it must keep working by opening `index.html`
  in a browser.
- A change that breaks one of the nine pages: a broken link between pages, a missing stylesheet or image, or a page
  whose layout no longer renders.

### Blocks: nothing private or unsafe goes public

- Real personal data (a real name with phone, e-mail, address or documents) in the forms, examples or README. The
  shop data is invented.
- A key, token or password for any service, in any file.
- A form whose `action` sends data to an outside address. Today the search form only opens `busca.html` and the
  other forms send nothing.
- An image or font from a source whose licence does not allow reuse, or without the credit the README already
  gives (Unsplash, Google Fonts).

### Suggestions only (never P0/P1)

- Accessibility (alt text, labels, contrast, focus), semantic HTML and responsive layout.
- Wording, naming and style.
