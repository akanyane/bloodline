# Bloodline

A live web chat with rooms, friends and accounts, written in [Blood](https://github.com/anomalyco/blood). History is stored in SQLite through `bsqlite`, the SQLite implementation written in Blood.

The server uses only Blood's own packages. The page is plain HTML, CSS and JavaScript compiled into the program, with no frameworks or downloads.

## Run it

You need Blood 0.0.23 and Clang 16 or newer.

```sh
blood pkg fetch
blood build -o ./bloodline
./bloodline
```

Open http://127.0.0.1:8181 and create an account. Avoid `blood run` with real passwords: it makes a development build, where Blood doesn't test its cryptography's protections.

| Variable | Default | Use |
|---|---|---|
| `BLOODLINE_PORT` | `8181` | Port, on `127.0.0.1` only |
| `BLOODLINE_DB` | `bloodline.db` | Database file |

Use `127.0.0.1` rather than `localhost`. Browsers send `localhost` the cookies of all your local projects, and the server refuses requests with more than 8 KB of headers (error 431).

## Code

| File | Contents |
|---|---|
| `main.blood` | Settings and server start |
| `web.blood` | HTTP routes and live events (SSE) |
| `auth.blood` | Accounts, passwords and sessions |
| `store.blood` | Tables and messages |
| `search.blood` | Message search |
| `reads.blood` | How far each person has read |
| `rooms.blood` | Open and private rooms |
| `profiles.blood` | Display names, texts and colors |
| `photos.blood` | Profile photos |
| `friends.blood` | Friend requests and private conversations |
| `assets.blood` | The page's HTML, CSS and JavaScript |
| `web_tests.blood` | Tests |

Before you commit, run `blood check`, `blood lint` and `blood test`.

GitHub runs the same checks on every pull request, then builds the program and starts it.

## Accounts

- Passwords are stored with Argon2id and a salt per account.
- Sessions last 30 days, in an `HttpOnly` cookie. The database keeps only a hash of the token.
- After 5 wrong passwords in a row, an account waits 30 seconds.
- Changing a password needs the current one and logs out the account's other devices.

If someone forgets their password, run this on the server, with the same `BLOODLINE_DB`:

```sh
./bloodline reset-password NAME
```

It prints a new random password and ends the account's sessions. If the server is running, pages that are already open keep getting messages until they reconnect; restart the server to cut them off.

## Profiles

Click your name to choose a display name, a short text, a color and a photo, or to change your password. Click someone else's name in a conversation to see their profile. Everyone with an account can see all profiles.

The page crops and shrinks photos before sending them, which also leaves out hidden details such as where they were taken. They are stored in the same SQLite file.

Usernames never change. Display names can repeat, so the `@username` stays beside them.

## Replies

Use the arrow beside a message to reply to it. The reply shows how the original starts, and clicking that goes to it, however old it is. Deleting the original also removes its text from the replies.

## Unread messages

- Rooms you've opened before and private conversations show how many messages you haven't read. The tab's title has the total.
- When you open a conversation, a line shows where the new messages start.
- The bell beside your name turns on notifications for private messages and replies to you, in that browser only. They show the message's text, and need Bloodline open in some tab.

## Search

The magnifying glass at the top searches the open conversation. A message is found when it has all the words, in any order. Capital letters and the accents of Western European languages don't matter, so `acao` finds "Ação". Deleted messages are never found.

## Rooms

- Open rooms are for everyone with an account. Joining a name that doesn't exist creates one with the first message.
- Private rooms show up only for their members. Whoever creates one is its owner, and can add friends and remove people.
- New members can read everything already said in the room.
- If the owner leaves, whoever joined next takes over. When the last member leaves, the room and its messages are deleted.
- An open room can't become private, or the other way around.

## Friends

- Add someone by username. Once they accept, you can talk in private.
- Private messages show when your friend has seen them, and unread ones are counted beside their name.
- Friends see when you have the chat open, and when you're typing to them. Neither is stored.
- Removing a friend closes the conversation for both. The messages stay in the database and come back if you become friends again.
- Blocking someone also removes them as a friend and refuses their requests until you unblock them. They aren't told, but they'll see that they can't add you.

## Deleting messages

Press the time beside one of your messages, then **Delete**. Everyone sees "Message deleted" in its place. The text is cleared from the message, but backups of the database still have it, and traces can stay in the database file until SQLite reuses the space.

## Releases

[Release Please](https://github.com/googleapis/release-please) keeps a release pull request open with the next version and changelog. Merging it tags the version and publishes a GitHub release.

It reads [Conventional Commits](https://www.conventionalcommits.org): `fix:` raises the patch version, `feat:` the minor version, and `feat!:` marks a breaking change. Other commit messages don't trigger a release.

On GitHub, first turn on **Settings > Actions > General > Allow GitHub Actions to create and approve pull requests**.

## Limits

- Anyone who can reach the server can create an account and read every open room, but not private rooms or conversations between friends.
- Trying to create a room with a private room's name tells you that the name is taken.
- Private messages aren't encrypted: whoever has the database file can read them.
- Blocking someone doesn't hide their messages in rooms.
- Accounts have no email address, so only someone with access to the server can reset a forgotten password.
- Don't put the server on the internet: it has no HTTPS, and Blood's cryptography is unaudited.

## License

[MIT](LICENSE)
