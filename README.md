# StudentBookSwap

> **Showcase repository.** This page presents the project and its results. The source code is kept private and is **available on request**: email [jallohmohamedlamarana3@gmail.com](mailto:jallohmohamedlamarana3@gmail.com).

**A bilingual (English / العربية) book-exchange platform for university students.** Students list the books they've finished with, find the ones they need, request a swap, agree on a time and place in a built-in chat, mark the exchange completed and rate each other. Administrators moderate users, listings and reports.

**Live demo:** https://jalloh3.pythonanywhere.com

**Authors:** [Mohamed Lamarana Jalloh](https://github.com/Jalloh3) and Hamza Nabil. Built as a Software Engineering course project.

![Home page](docs/screenshots/home.jpg)

## Screenshots

| Browse the shelf | Request a book |
|---|---|
| ![Browse](docs/screenshots/browse.jpg) | ![Book detail and request](docs/screenshots/book-detail.jpg) |
| **Exchanges, with a progress line** | **Chat to arrange the hand-over** |
| ![Exchanges](docs/screenshots/exchanges.jpg) | ![Chat](docs/screenshots/chat.jpg) |
| **Full Arabic, right-to-left** | **Admin: reports from students** |
| ![Arabic home page](docs/screenshots/arabic-home.jpg) | ![Admin reports](docs/screenshots/admin-reports.jpg) |

<p>
  <img src="docs/screenshots/mobile-home.jpg" alt="Home page on a phone" width="260">
  <img src="docs/screenshots/mobile-chat.jpg" alt="Chat on a phone" width="260">
</p>

## Features

**For students**
- List books with a photo, or get a generated "cloth binding" cover made from the title.
- Browse and filter by title, author, condition and city, and sort by newest, title or best-rated owner.
- Request a book and offer one of your own in return, or ask without offering anything.
- Each exchange follows the same steps: request → accept → chat → mark as completed → rate each other. A progress line shows where every exchange stands.
- Chat with typing indicator, "Seen" status, photo sharing, and a notification when a message arrives.
- Profiles with ratings and reviews.
- Account settings: change your password, or delete your account and all its data.
- Report a student for no-shows, misdescribed books or inappropriate messages.
- Complete English and Arabic interface, including right-to-left layout and translated notifications.
- Works on phones, with a bottom tab bar.

**For administrators**
- Overview of users, listings and completed swaps.
- Search users, and ban, unban or delete them.
- Remove listings (the owner is notified).
- Review reports, then ban the student or mark the report resolved.
- Create one-time password-reset links for students who forgot their password.

**Security and reliability**
- Passwords hashed (Werkzeug).
- CSRF protection on every form.
- Login rate limiting.
- One-time password-reset links that expire.
- Secure session cookies.
- Content Security Policy with per-request nonces, plus other security headers.
- Uploaded photos checked to be real images, resized and stripped of EXIF/GPS metadata. They are only served to logged-in users, and chat photos only to the two people in the chat.
- Database migrations (Flask-Migrate / Alembic).
- Rotating logs and a friendly error page.
- `/healthz` health check and a backup script.
- 15 automated test groups.

## Design

The interface was redesigned around **Nielsen's 10 usability heuristics** and the **Gestalt principles**, with a "library binding" visual identity: bottle-green, saffron and stamp-blue on a paper background. Headings use Literata, and the Arabic interface uses Amiri with IBM Plex Sans Arabic. All fonts and icons are bundled, so the app works offline. Text contrast meets WCAG AA. **[DESIGN.md](DESIGN.md)** maps every heuristic and principle to the features that apply it.

## Architecture and diagrams

| | |
|---|---|
| **Use cases** | **Entity-relationship diagram** |
| ![Use case diagram](docs/diagrams/use-case.jpg) | ![ERD](docs/diagrams/erd.jpg) |
| **Class diagram** | **Layered (MVC) architecture** |
| ![Class diagram](docs/diagrams/class-diagram.jpg) | ![Architecture](docs/diagrams/architecture-mvc.jpg) |

Sequence diagrams for both exchange types (book-for-book swap, and request without a book offered) are in [`docs/diagrams`](docs/diagrams).

The implementation adds a few tables to the original ERD:
- **Reviews.transactionID**: each person reviews each exchange once.
- **Reports**: students reporting other students.
- **ChatPresence**: typing indicator and read status.
- **LoginAttempts**: rate limiting.

**Chat.transactionID** is unique, enforcing the 0..1 "opens" relationship.

**Tech stack:**
- Python 3.10+, Flask 3, Flask-SQLAlchemy, Flask-Migrate (Alembic)
- SQLite, or PostgreSQL in production
- Jinja2 templates, vanilla CSS and JavaScript, Pillow
- Waitress or Gunicorn as the server
- pytest and Playwright for testing

## Exchange workflow

Request → accept → chat → mark as completed → rate each other. When an exchange completes, both books become **Exchanged**, and any other pending requests for those books are closed automatically.

## Authors

- **Mohamed Lamarana Jalloh**: [github.com/Jalloh3](https://github.com/Jalloh3)
- **Hamza Nabil**

## Source code

The full source code is in a private repository. If you are a recruiter, lecturer or reviewer and would like to see it, email [jallohmohamedlamarana3@gmail.com](mailto:jallohmohamedlamarana3@gmail.com) and I will share it with you.

## Copyright

© 2026 the authors listed above. All rights reserved. See [LICENSE](LICENSE).
