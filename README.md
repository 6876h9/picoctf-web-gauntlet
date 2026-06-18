# picoCTF - Web Gauntlet

Writeup and exploit script for the **Web Gauntlet** challenge from picoCTF (Web Exploitation category).

## Challenge Information

| Field | Value |
|---|---|
| Name | Web Gauntlet |
| Category | Web Exploitation |
| Difficulty | Medium |
| Points | 1 (Practice / Gym scoring) |
| Author | madStacks |
| Platform | picoCTF |
| Original event | picoCTF 2020 Mini-Competition |

## Description

The challenge gives two endpoints: a login form and `filter.php`. The objective is to log in
as `admin` without knowing valid credentials. `filter.php` discloses the list of substrings
currently blacklisted from the login form. Every time the filter is successfully bypassed, a
server-side round counter (`$_SESSION["round"]`) advances and the blacklist for the next round
gets stricter. Clearing five rounds in a row unlocks the flag.

## Hints provided

1. You are not allowed to log in with valid credentials.
2. Write down the injections you use in case you lose your progress.
3. For some filters it may be hard to see the characters - always check the raw hex in the response.
4. sqlite
5. If your cookie keeps getting reset, try using a private browser window.

## Recon

Requesting `/filter.php` directly does not return a blank page, it echoes the blacklist active
for the current round. The full PHP source behind that page (`screenshots/02-filter-source-disclosure.png`)
shows exactly what is being filtered, round by round:

```php
if ($round === 1) {
    $filter = array("or");
} else if ($round === 2) {
    $filter = array("or", "and", "like", "=", "--");
} else if ($round === 3) {
    $filter = array(" ", "or", "and", "=", "like", ">", "<", "--");
} else if ($round === 4) {
    $filter = array(" ", "or", "and", "=", "like", ">", "<", "--", "admin");
} else if ($round === 5) {
    $filter = array(" ", "or", "and", "=", "like", ">", "<", "--", "union", "admin");
} else if ($round >= 6) {
    if ($view) {
        highlight_file("filter.php");
    }
}
```

Two details drive the entire exploit:

- Hint 4 confirms the backend is **SQLite**. SQLite supports two comment styles (`--` and
  `/* */`) and a string concatenation operator (`||`). As soon as one trick gets blacklisted,
  the other is still available.
- Round 6 has no filter at all defined. It exists only so that hitting `filter.php` while
  `$round >= 6` triggers `highlight_file("filter.php")`, which prints the page's own source -
  including the flag, which lives in a PHP comment at the bottom of the file and is never
  rendered during normal execution.

So the actual goal is: clear rounds 1 through 5 inside the same session, then request
`filter.php` once more.

## Exploitation

The login form submits a `username` and `password` field to the site root. The query backing
it follows the standard layout for this challenge:

```sql
SELECT * FROM users WHERE username='<username>' AND password='<password>'
```

The password for `admin` is unknown, so every payload below is built to drop the
`AND password=...` clause from the query entirely rather than to satisfy it. Each round shows
the cumulative blacklist active at that point and the payload used to get past it.

### Round 1 - blacklist: `or`

Username: `admin'-- `
Password: anything

`--` opens a line comment in SQLite and the word "or" is never used, so the password check is
simply commented out:

```sql
SELECT * FROM users WHERE username='admin'-- ' AND password='whatever'
```

### Round 2 - blacklist: `or`, `and`, `like`, `=`, `--`

Username: `admin'/*`
Password: anything

`--` is now blocked, so the block-comment style is used instead. SQLite does not require the
closing `*/` if the comment runs to the end of the input:

```sql
SELECT * FROM users WHERE username='admin'/*' AND password='whatever'
```

### Round 3 - blacklist: ` ` (space), `or`, `and`, `=`, `like`, `>`, `<`, `--`

The space character is quietly added to the blacklist here. It renders as nothing in a normal
browser response, which is exactly what hint 3 is warning about - the raw hex of the response
needs to be checked to notice it at all. The round 2 payload never used a space, so it carries
over unchanged: `admin'/*`.

### Round 4 - blacklist: ` `, `or`, `and`, `=`, `like`, `>`, `<`, `--`, `admin`

Username: `admi'||'n'/*`
Password: anything

The literal word `admin` is now blocked. Instead of typing it, it gets reconstructed at query
time: `||` is SQLite's string concatenation operator, so `'admi'||'n'` evaluates to `admin`
only after the filter has already approved the raw input - the five-letter substring `admin`
never appears anywhere in what is actually submitted:

```sql
SELECT * FROM users WHERE username='admi'||'n'/*' AND password='whatever'
```

### Round 5 - blacklist: ` `, `or`, `and`, `=`, `like`, `>`, `<`, `--`, `union`, `admin`

`union` joins the blacklist, but the round 4 payload never relied on it, so it is reused
unchanged: `admi'||'n'/*`.

Clearing round 5 advances the session to round 6 and returns a success message indicating the
gauntlet is complete.

### Retrieving the flag

With the session now at round 6, requesting `/filter.php` again triggers
`highlight_file("filter.php")`, which dumps the file's own source. The flag sits in a comment
directly above the closing `?>` tag, never normally sent to the browser:

```php
// picoCTF{y0u_m4d3_1t_79a0ddc6}
```

## Flag

```
picoCTF{y0u_m4d3_1t_79a0ddc6}
```

## Running the exploit script

```bash
python3 exploit.py http://<instance-host>:<instance-port>
```

`exploit.py` keeps a single `requests.Session()` open across all five attempts so the
`PHPSESSID` cookie - and with it the server-side round counter - persists between requests,
then pulls the flag straight out of `filter.php` once round 5 is cleared.

Note: picoCTF assigns a fresh random hostname and port to every instance, so the URL shown in
the screenshots will already have expired. Field names (`username`, `password`) and the POST
target (site root) match the standard layout of this challenge; if a given instance differs,
adjust the constants at the top of `exploit.py` accordingly.

## Lessons learned

Blacklist-based input filtering is rarely sufficient on its own. Every round here was beaten by
reaching for an equivalent SQL construct the filter had not (yet) listed - first a comment,
then the alternate comment style, then string concatenation to rebuild a blocked keyword. SQLite's
flexible syntax (`--`, `/* */`, `||`) makes this kind of bypass considerably easier than it
would be against a stricter parser. The actual fix is parameterized queries / prepared
statements, which make a keyword blacklist irrelevant in the first place because user input is
never treated as part of the SQL syntax.

## Screenshots

| File | Description |
|---|---|
| `screenshots/01-challenge-overview.png` | Challenge card on picoCTF: description, instance links, and the five hints |
| `screenshots/02-filter-source-disclosure.png` | Full source of `filter.php`, disclosed via `highlight_file()` after clearing round 5, flag visible in the trailing comment |
| `screenshots/03-flag-icon.png` | Flag-submission icon from the picoCTF challenge UI |

## Tools used

- Browser, for submitting login attempts and reading each round's filter
- Python 3 with `requests`, for the automated solver in `exploit.py`

## Author

[6876h9](https://github.com/6876h9)
