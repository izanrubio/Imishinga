# Imishinga

Imishinga is a Trello-style kanban app for personal boards. Each signed-in user owns their boards, lists, and cards, and can organise work with labels, due dates, checklists, comments, and file attachments.

Built by [Izan Rubio Cerezo](https://izanrubio.site), a junior full-stack developer.

## Features

- **Authentication** — email and password login, session regeneration, and logout. Accounts are created by seeding the database.
- **Boards** — create, edit, and delete boards with a name, optional description, and one of eight background colours. The boards index shows list and card counts. Deleting a board asks for confirmation and reports how many lists and cards will be removed.
- **Lists** — add, rename, and delete lists on a board. Drag lists to reorder them.
- **Cards** — add cards to a list, then open a detail modal to edit the title, description, and due date. Mark a card complete, clear its due date, or delete it. Drag cards within a list or across lists.
- **Card badges** — compact cards show labels, due-date tone (upcoming, today, overdue, or completed), checklist progress, comment count, and attachment count.
- **Labels** — create, edit, and delete board labels in eight colours, then toggle them on a card.
- **Checklists** — add multiple checklists to a card, rename or delete them, and add, edit, complete, or remove items.
- **Comments** — post comments on a card (up to 2,000 characters) and delete your own comments. Newest comments appear first.
- **Attachments** — upload images, PDF, text, CSV, Office documents, or ZIP files up to 10 MB. Files are stored privately and served only to the board owner. Images can be viewed inline or downloaded. Deleting a card, list, or board also removes the files from disk.
- **Access control** — a board is visible only to its owner. Requests for another user's board, list, card, or attachment return a 404 page.
- **Responsive UI** — the board view uses a full-height layout with horizontally scrolling lists on smaller screens.

## Tech stack

| Layer | Choice |
| --- | --- |
| Language | PHP 8.3+ |
| Framework | Laravel 13 |
| UI | Livewire 3, Blade, Alpine.js |
| Styling | Tailwind CSS 4, Instrument Sans |
| Drag and drop | SortableJS |
| Bundler | Vite 8 |
| Database | MySQL 8.4 (Laravel Sail) |
| Tests | PHPUnit 12, 110 feature and unit tests |
| Local environment | Laravel Sail (Docker) |

## Architecture

The HTTP surface is small. Full-page Livewire components handle login, the boards index, and a single board. Nested Livewire components own the card-detail workflows.

| Component | Role |
| --- | --- |
| `App\Livewire\Auth\Login` | Guest login form |
| `App\Livewire\Boards\Index` | Board list, create/edit modal, delete confirmation |
| `App\Livewire\Boards\Show` | Lists, cards, reordering, card modal, due dates, completion, label toggles |
| `App\Livewire\Boards\LabelManager` | Board label CRUD |
| `App\Livewire\Boards\ChecklistManager` | Checklists and items on a card |
| `App\Livewire\Boards\CommentManager` | Card comments |
| `App\Livewire\Boards\AttachmentManager` | Card file uploads and deletes |

`BoardPolicy` authorises `viewAny`, `view`, `create`, `update`, and `delete` against the board owner. Livewire actions call `$this->authorize(...)` before mutating data. Nested resources (lists, cards, labels, checklists, comments, attachments) are loaded through the current board or card and abort with 404 when they do not belong to the signed-in user.

Child components dispatch `labels-updated`, `checklists-updated`, `comments-updated`, and `attachments-updated` so the board view can refresh badges. SortableJS handles list and card dragging in the browser and then calls Livewire reorder actions. Alpine.js covers local UI state such as inline rename fields and dialogs.

Attachments live on the `local` disk. `AttachmentController` streams a file only after confirming the signed-in user owns the board. Eloquent cascade deletes remove database rows; `Attachment::purgeFilesForCardIds()` deletes the matching directories because those cascades never fire model events.

Board and label colours are PHP enums (`BoardColor`, `LabelColor`) that map stored values to complete Tailwind class names.

HTML mockups for the main screens live in [`design/`](design/). They are design references for the Blade/Livewire UI.

## Requirements

- Docker and Docker Compose (recommended, via Laravel Sail)
- Or, without Docker: PHP 8.3+, Composer, Node.js, npm, and MySQL

## Run locally

Clone the repository and install PHP dependencies (Sail is a Composer package):

```bash
git clone https://github.com/izanrubio/Imishinga.git
cd Imishinga
cp .env.example .env
composer install
```

Start Sail, generate an application key, migrate, and seed a demo user:

```bash
./vendor/bin/sail up -d
./vendor/bin/sail artisan key:generate
./vendor/bin/sail artisan migrate --seed
./vendor/bin/sail npm install
./vendor/bin/sail npm run dev
```

The app is then available at [http://localhost](http://localhost).

Seeded login:

- Email: `test@example.com`
- Password: `password`

To set the browser title and related UI strings, you can change `APP_NAME` in `.env` to `Imishinga`.

### Without Sail

Point `.env` at a local MySQL database (`DB_HOST=127.0.0.1` and your credentials), then:

```bash
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate --seed
npm install
npm run dev
php artisan serve
```

`composer setup` installs dependencies, copies `.env` if needed, generates a key, migrates, and builds frontend assets.

## Tests

PHPUnit uses the MySQL database named `testing`. Sail creates that database when the MySQL container starts.

```bash
./vendor/bin/sail artisan test
```

Without Sail, create a `testing` database the app user can access, then:

```bash
composer test
```

or:

```bash
php artisan test
```

The suite covers login, board and list CRUD, card moves, labels, checklists, comments, attachments (including private downloads and file cleanup), and the 404 page.
