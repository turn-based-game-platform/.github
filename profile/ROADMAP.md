# Roadmap

What has shipped, what is being built and what comes next — the features a player sees and the fixes that matter.
Plans can change; the order and the content of a release may move.

## Shipped

- **0.3.0 — Server-authoritative games.** Tic-tac-toe, battleship and reversi: the server owns every rule, each player
  sees the board through their own eyes, every move is pushed to the players in real time.
- **0.4.0 — The foundation.** Registration with email confirmation and sign-in on the platform's own pages, protected
  against password guessing; one error format the apps can translate; lists that page through any amount of data;
  avatars; bans and account deactivation; the owner appoints the admins.
- **0.4.1 — The platform as a release.** The whole platform starts with one command from its released images, each
  pinned; every release is played through end to end — players registering, chatting and playing — before it ships.
- **0.4.2 — A correctness and security pass over every service.** Nothing answers without a sign-in unless it is meant
  to; someone else's game, chat, invitation or profile answers "not found", so a stranger learns nothing about it; a
  request's size is bounded; a game refuses a move its rules do not know; a board or a profile is never shown out of
  date.
- **0.4.3 — Names and access, done right.** A unique nickname and an optional display name in any language; a ban, a
  closed account or an admin's rights taken end the account's sessions and live connections at once, and a banned
  player is told why; signing out really signs out — the next sign-in asks for the password again.
- **0.4.4 — Account security.** A password of 16 characters and more, with a random one suggested; change it, or reset
  a forgotten one by email; change the email address — and take the account back from the previous one; passkeys for
  every account, the admin panel by passkey alone; guessing a password locks out only the guesser. The API the apps
  are built on is described whole, every response typed.
- **0.4.5 — Run as in production.** Every request traced through the services, the database and the message bus, and
  each service's load watched; the logs kept for a set time and set up together with the platform; a message that
  failed can be sent again once its cause is fixed; a secure way in from the internet, closed at first; the
  API documents readable and alike in every service.
- **0.4.6 — Kept safe.** The whole platform on the latest .NET security fixes; every image built for the machine it
  runs on alone — the largest now a third of its former size; a server that keeps only the releases it may return to
  and writes far fewer lines.

## Now — 0.5.0

- **Site.** The web app begins with its welcome page: what the platform is and which games it has, at a glance, in
  English, German, French and Russian, in a light and a dark theme, on a phone and on a desktop. This page alone is open to all; the
  rest follows with the opening. From here on the app ships with every release.

## Next, in this order

A release gets its number when the work on it starts.

- **Account:** sign up and sign in from the app, your profile — a nickname, a name, an avatar —, account pages and
  emails in the app's look and in your language.
- **Chat:** find a player and write to them, live.
- **First game:** tic-tac-toe and reversi in the browser, from an invitation in a chat to the result.
- **Analytics:** dashboards of how the platform is used — registrations, sign-ins, messages, games.
- **Games:** a catalog of games with their options, battleship in the browser, looking back through a game move by move.
- **In touch:** who is online, busy or invisible; favorite players; several devices at once; browser notifications for
  your turn and new messages.
- **Groups:** group chats, a feed of your chats with unread counts, message search.
- **Lobby:** a game opens as a lobby in a chat — players join, the host starts; looking for a game; a time limit per
  turn.
- **Admin panel:** players, chats and games in one place, moderation within set bounds, calling an admin from a chat, a
  journal of every admin action.
- **Opening:** anyone may register and play; a player can block another.
- **Later — Progression:** statistics, levels and achievements.
