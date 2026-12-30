<img src="assets/yokla.svg" width="96" alt="">

# Yokla

**English** · [Türkçe](README.tr.md)

A small Windows program for trying out HTTP APIs. It reads an OpenAPI or Swagger description, turns it into a folder of requests with fields to fill in, picks up the token when you log in, and runs several requests in a row with a short command. The name is Turkish for "check on it". Written in [iyi](https://iyi.dev) with [kilim](https://github.com/Tuntii/kilim). The window is in English or Turkish.

![A request of an API and its answer](docs/main.jpg)

## Download

`Yokla.exe` is on the [releases page](https://github.com/hakansen/iyi-yokla/releases/latest). There is no installer. It is not code-signed, so SmartScreen may warn you the first time: **More info > Run anyway**.

## Open an API

Press **Open API** and give the address of the server, the address of the description, or a file. OpenAPI 3 and Swagger 2 are read, as JSON or YAML. With only the server's address, Yokla looks in the usual places (`/openapi.json`, `/swagger/v1/swagger.json`, `/v3/api-docs` and a few more) and in the Swagger page itself.

- Every route becomes a request, under the same headings as in the description.
- Path, query, header and body parts become fields. The body also starts with an example.
- **Read again** brings in the changes of the API and keeps what you had filled in. Requests the API no longer has go away.

You can also type an address yourself and press Enter. `{names}` in it become fields.

Each request you open gets a tab with its own answer. A middle click, the cross or Ctrl+W closes it; one closed without saving can be brought back from the status bar.

## Folders

Drag a folder to change its place in the list; a right click renames, moves or removes it.

Click a folder to see what its requests share. There are three tabs.

**Variables** has a name and a value on each row. Write `{{base}}` in an address, a header, a field or the body, and the value of `base` goes there.

![Sign-in of a folder](docs/auth.jpg)

**Sign-in** has a card for each way to say who you are: a Bearer token or JWT, a user and password, or an API key in a header or in the address. They go with every request of the folder, to the server of `base` only. What is left empty is not sent.

The token fills itself in. When an answer from that server has a field such as `access_token`, `token`, `jwt` or `bearer`, it is taken, and a `refresh_token` goes into the variable of that name. For a JWT the card shows how long it is good. A check box turns this off.

![Commands of a folder](docs/commands.jpg)

**Commands** run several requests one after the other. Open one to see its steps:

| Step | What it does |
| --- | --- |
| Send a request | sends one of the folder's requests; a `{name}` in its path can be filled in for this step |
| Set a variable | takes a value of the last answer, such as `$.id` or `$.data[0].id`, or a text |
| Wait | waits that many milliseconds |

A command stops at the first request that does not go well. Commands also stand in the list on the left, where a click runs them.

## Code and answers

![A request as code](docs/code.jpg)

`</>` beside the answer opens the request as code: cURL, JavaScript fetch and axios, XMLHttpRequest, jQuery, Python, PowerShell, PHP, C#, Go or wget. **Run** starts it on this computer and shows what it wrote. That works for cURL, fetch, Python, PowerShell, PHP and Go when their program is installed; the others can be copied. The code has the real values in it, your token too, so look before you share it.

Select a value in the answer and press **Set variable**, or Ctrl+D, or right-click it. The name is taken from its key.

JSON and XML have colours in the body and in the answer. **Beautify** lays the body out. A bracket or tag without its partner is underlined, and the line above says where it is and what is expected there. With the caret at a bracket of JSON its partner lights up.

## Rules

What the answer has to be like, on the **Rules** tab of a request: its status code (`200`, or `2xx` for all from 200 to 299), the longest time it may take, or a text it has to contain. Spaces and line breaks do not count in the text. Without rules, any status from 100 to 399 is good.

## Checks

![Watched requests](docs/checks.jpg)

**Watch** puts a saved request on the **Checks** page, where it is sent now and then. Each bar is one check: the higher, the slower, and red when a rule did not hold. A message tells when an address stops being well and when it is back. Only GET, HEAD and OPTIONS requests can be watched, as the others may change something on the server.

## Help and settings

The question mark at the top right explains in short what each part is for.

The gear at the top right, or Ctrl+comma, opens the settings. The language is English until you choose Turkish. The theme follows Windows, or stays light or dark. The font size goes from 100% to 200% for large monitors, and the buttons and rows grow with it. A choice holds at once, and the open tabs stay. The window opens where you left it, at the same size.

## Keys

F1 opens the help on the page you are on. Ctrl+O opens an API, Ctrl+N starts a request, Ctrl+Enter sends, Ctrl+S saves, Ctrl+W closes the tab, Ctrl+L goes to the address, Ctrl+P to the list of requests, Ctrl+D sets a variable from the selection, Ctrl+F goes to the search in the answer, F3 to the next place found.

## Build

Windows 10 or 11, iyi 0.22.0 and the Visual C++ build tools.

```powershell
iyi build --release yokla.iyi -o Yokla.exe
```

Tests: `iyi test test`

## Limits

- Folders are kept in `%LOCALAPPDATA%\Yokla\folders.dat`, encrypted for your Windows user. A copy of the file cannot be read on another computer. The settings are beside it in `settings.json`.
- References to other files in a description are not followed.
- No file upload, and no OAuth sign-in through a browser: paste such a token into the variables.
- Checks run while the window is open, and their bars are gone when it closes.
- An answer can be 5 MB at most, a description 40 MB.
- A server without TLS 1.3 is reached through Windows' own library. There, a cancelled request holds up the next one until the server answers or 30 seconds are over.

## Developer

[hakan.sen.com.tr](https://hakan.sen.com.tr) · [github.com/hakansen](https://github.com/hakansen)

## License

[MIT](LICENSE). Parts by others are in [THIRD-PARTY.txt](THIRD-PARTY.txt).
