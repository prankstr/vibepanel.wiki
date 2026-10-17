VibePanel follows your system locale (`LANGUAGE`, `LC_ALL`, `LC_MESSAGES`, `LANG`) and falls back to English when there's no translation.

Available translations: Simplified Chinese (`zh_CN`).

Translations are embedded in the binary and written to `$XDG_RUNTIME_DIR` on startup, so they work no matter how VibePanel is installed. If `XDG_RUNTIME_DIR` isn't set the UI stays in English.

> [!NOTE]
> Clock formats like `%a` and `%b` are not translated yet and always show English day and month names.

## Contributing a Translation

Requires GNU gettext and `xtr` (`cargo install xtr`).

```sh
cd crates/vibepanel/po
msginit -i vibepanel.pot -l <lang> -o <lang>.po
# translate <lang>.po
make
```

Then add the language to `CATALOGS` in `crates/vibepanel/src/i18n.rs` and open a PR.
