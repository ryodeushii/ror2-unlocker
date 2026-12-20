# RoR2 Unlocker

Edit a local Risk of Rain 2 profile. Unlock survivors, alternate skills, skins, and artifacts, complete profile achievements, mark items and equipment as found, or set your lunar coin balance. Preview the changes before saving and keep a copy of the original.

- **[Open the web editor](https://ryodeushii.github.io/ror2-unlocker/)** to edit in your browser without installing anything. Your file stays in the tab.
- **[Find desktop builds in GitHub Actions](https://github.com/ryodeushii/ror2-unlocker/actions/workflows/build.yml)** for a Linux AppImage or a Windows `.exe` or `.msi` installer. Sign in to GitHub and open a successful run to download its artifact, if still available. Windows builds are unsigned unless configured otherwise.

![Hosted web editor previewing Acrid, Loader, and a lunar coin change from 7 to 250 in a synthetic demo profile](assets/web-editor.png)

## Edit your profile

Close Risk of Rain 2 and wait for Steam Cloud to finish syncing before opening a profile. For Steam, look for your `.xml` file under `userdata/<account-id>/632360/remote/UserProfiles/` in your Steam client folder.

1. Choose **Open profile XML** to select your file.
2. Select the unlocks you want to add. Use search and filters to narrow the catalog, or use **Stage visible missing** to select the filtered results.
3. If you want to change your lunar coins, enter a whole number from `0` to `2,147,483,647`. A lower balance is safer because earning more coins near the maximum can cause an overflow in the game.
4. Choose **Preview changes** to review the exact additions and any coin change.

### Finish in the browser

1. Choose **Prepare downloads**.
2. Choose **Download original backup** and keep that copy.
3. Choose **Download modified profile**.
4. With the game still closed, replace the original XML with the modified file. Use the original filename, not the downloaded `.unlocked.xml` name.

The web editor does not upload your XML, store it in browser storage, or write to the source file. It cannot detect changes to the on-disk file after opening it. If the file has changed, reopen it and preview your edits again before replacing it.

### Finish in the desktop app

Choose **Save with backup**. The app checks whether the profile changed since you opened it and asks you to reopen it if needed. On a changed save, it writes an exact backup beside the profile before replacing the original.

To restore either backup, close the game and copy the backup over the profile using the original filename. Steam Cloud can overwrite local edits, so check which copy you want to keep if Steam reports a conflict.

## Compatibility

- Both editions accept unnamespaced, UTF-8 `UserProfile` XML files up to 32 MiB. Neither needs a game installation to edit the file.
- The catalog contains 699 entries through **Hallowed Concepts** (Steam build `25475991`). New game updates and mod-specific unlocks may not appear in the catalog.
- Unlock edits add progress without removing existing unlocks. The editor preserves unrelated XML, including run statistics and unknown identifiers. It does not change DLC ownership or Steam-account achievements.

## Develop and build

Use stable Rust, Node.js 24 or newer, and pnpm `11.28.5`. For desktop builds, install the [Tauri platform prerequisites](https://v2.tauri.app/start/prerequisites/) for your target OS. The Linux workflow also installs `patchelf` for AppImage packaging.

```sh
rustup target add wasm32-unknown-unknown
cargo install wasm-bindgen-cli --version 0.2.129 --locked
pnpm install --frozen-lockfile
```

| Edition | Run locally | Build | Output |
| --- | --- | --- | --- |
| Web | `pnpm web:dev` | `pnpm web:build` | `dist-web/` (base path `/ror2-unlocker/`) |
| Desktop | `pnpm desktop:dev` | `pnpm desktop:build` | `target/release/bundle/` (Linux AppImage, Windows NSIS and MSI installers) |

Run `pnpm check` for frontend checks and `cargo test -p ror2-profile-core --locked` for the shared editing engine.

## License

Original project code is licensed under the [MIT License](LICENSE). Third-party game data and assets are not covered by that license.
