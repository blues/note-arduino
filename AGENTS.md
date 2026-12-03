# AGENTS.md

Guidance for AI coding agents writing Arduino or PlatformIO firmware that uses
this library to talk to a Blues Notecard. To change the library itself, see
[Working on this repository](#working-on-this-repository).

- Library: `Blues Wireless Notecard`, included with `#include <Notecard.h>`. It
  wraps [note-c](https://github.com/blues/note-c).
- Prefer retrieval to memory. Take every request, argument and response field
  name from the Notecard API reference or the Blues Expert MCP below, never
  from training data.

## Install

- Arduino IDE: Library Manager, search for "Blues Wireless Notecard".
- arduino-cli: `arduino-cli lib install "Blues Wireless Notecard"`
- PlatformIO: `lib_deps = blues/Blues Wireless Notecard`

## Initialize

Declare one global `Notecard notecard;` and call `begin()` once in `setup()`,
before any request. Pick the call that matches the wiring:

```cpp
#include <Notecard.h>

Notecard notecard;

void setup() {
    Serial.begin(115200);
    notecard.setDebugOutputStream(Serial); // optional: log JSON traffic

    notecard.begin();                       // I2C on Wire, address 0x17
    // notecard.begin(Serial1, 9600);       // Serial: Notecard's main UART, fixed at 9600
}
```

## Requests and commands

- `notecard.newRequest("name")` builds a `req`. Notecard always answers it.
  Send it with `notecard.requestAndResponse(req)` to read the reply, or
  `notecard.sendRequest(req)` when success or failure is all you need.
- `notecard.newCommand("name")` builds a `cmd`. Notecard sends no reply, by
  design, so nothing reports whether it took effect. Send it with
  `notecard.sendRequest(cmd)`, which can return `true` even when sending
  failed, and use a `cmd` only when no one needs the result.
- Add arguments with `JAddStringToObject()`, `JAddNumberToObject()`,
  `JAddBoolToObject()` and `JAddObjectToObject()`.
- Both send calls free the request. Never use or free it afterwards.
- Check every reply with `notecard.responseError(rsp)`, which is also `true`
  for `NULL`, then free it with `notecard.deleteResponse(rsp)`.

## Common calls

Point Notecard at a Notehub project and set how often it syncs (`hub.set`):

```cpp
#define PRODUCT_UID "" // ask the user for their Notehub project's ProductUID

J *req = notecard.newRequest("hub.set");
JAddStringToObject(req, "product", PRODUCT_UID);
JAddStringToObject(req, "mode", "periodic");
JAddNumberToObject(req, "outbound", 60); // minutes between uploads
notecard.sendRequest(req);
```

Data sent to/from Notecard and Notehub are sent in the form of Notes (JSON
events queued in a Notefile and synced between Notecard and Notehub). First
define the Notefile with a template (`note.template`), once at startup. Its body
gives each field's type with a constant from `note.h`, such as `TFLOAT32`,
`TINT32`, `TBOOL` or `TSTRINGV`; see
[Working with Note Templates](https://dev.blues.io/notecard/notecard-walkthrough/low-bandwidth-design.md#working-with-note-templates).
Templated Notes take less memory and data, and a Notefile without a template
holds at most 100 unsynced Notes.

```cpp
J *tpl = notecard.newRequest("note.template");
if (tpl != NULL) {
    JAddStringToObject(tpl, "file", "sensors.qo");
    J *body = JAddObjectToObject(tpl, "body");
    if (body != NULL) {
        JAddNumberToObject(body, "temp", TFLOAT32);
        notecard.sendRequest(tpl);
    } else {
        JDelete(tpl); // without a body, note.template clears the template
    }
}
```

Then add each Note (`note.add`), with a body that matches the template:

```cpp
J *req = notecard.newRequest("note.add");
if (req != NULL) {
    JAddStringToObject(req, "file", "sensors.qo");
    J *body = JAddObjectToObject(req, "body");
    if (body != NULL) {
        JAddNumberToObject(body, "temp", 21.5);
    }
    notecard.sendRequest(req);
}
```

Read a value from a reply (`card.temp`):

```cpp
J *rsp = notecard.requestAndResponse(notecard.newRequest("card.temp"));
if (!notecard.responseError(rsp)) {
    double celsius = JGetNumber(rsp, "value");
}
notecard.deleteResponse(rsp);
```

## Don't

- Don't invent requests, arguments or response fields. If `api_docs` or the
  Notecard API reference doesn't list a name, it doesn't exist.
- Don't make up a ProductUID or repeat one through the code. Define
  `PRODUCT_UID` once and ask the user for the value.
- Don't call `notecard.logDebug()` or `logDebugf()`. They are deprecated; use
  `setDebugOutputStream()`.
- Don't add `"sync": true` to every Note outside a demo. Each one requests an
  immediate sync; let `hub.set` set the upload interval.
- Don't use `env.set`; it is deprecated. Set environment variables in Notehub,
  or use `env.default` for a default value.

## Notecard API

Notecard requests change with Notecard firmware. Look up each one you use:

- Blues Expert MCP, `https://mcp.blues.io/expert/mcp` (no sign-in): read a
  request's arguments with `api_docs`, and check every request you write with
  `api_validate` before you put it in code.
- [Notecard API reference](https://dev.blues.io/api-reference/notecard-api.md),
  with one page per category, such as `card`, `hub` and `note`.

## Docs and tools

- Library guide: <https://dev.blues.io/tools-and-sdks/firmware-libraries/arduino-library.md>.
  Any dev.blues.io page has a markdown twin: append `.md` to its URL.
- Example sketches, including templates, inbound requests, power control and
  binary transfers, are in the library's `examples/` folder:
  <https://github.com/blues/note-arduino/tree/master/examples>.
- Where sources disagree, `Notecard.h` decides this library's C++ API and the
  Notecard API reference decides request names and arguments.

## Working on this repository

Only when changing this library's own source, tests or CI:

- Follow [CONTRIBUTING.md](https://github.com/blues/note-arduino/blob/master/CONTRIBUTING.md)
  and run `./scripts/run_unit_tests.sh` before opening a pull request.
- `src/note-c` is a git subtree of note-c. Fix note-c upstream, not here.
