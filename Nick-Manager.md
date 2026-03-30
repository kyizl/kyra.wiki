# Nick Manager

The Nick Manager lets you map a player's **in-game nick** to their **real PikaNetwork username**. Once mapped, the overlay fetches stats for the real account whenever the nicked name is detected — either through auto-detection or manual entry.

## Opening the Nick Manager

Click **☰ Menu → Nicks**.

## Adding a Nick Mapping

1. Click the **+ Add** button in the top-right corner.
2. A dialog appears with two fields:
   - **In-game Nick** — the fake username the player is using in-game (exactly as it appears in chat)
   - **Real Username** — their actual PikaNetwork account name
3. Press **Save** or hit **Enter** to confirm.

Nick matching is **case-insensitive** — `FakeNick`, `fakenick`, and `FAKENICK` all resolve to the same real account.

## Editing a Nick Mapping

Hover over any row in the Nick Manager table to reveal the **edit (✏️)** and **delete (🗑️)** buttons on the right. Click the pencil icon to open the same dialog with the existing values pre-filled. Edit as needed and click **Save**.

## Removing a Nick Mapping

Hover over a row and click the **delete (🗑️)** icon. The mapping is removed immediately.

## How Nicks Are Resolved

Whenever a player is added (manually or automatically), the overlay checks the nick list:

1. The detected/typed name is looked up against all saved nicks (case-insensitive).
2. If a match is found, the **real username** is used for the API lookup.
3. The player row shows the nick visually (in the nick color) but all stats belong to the real account.

If no match is found, the detected name is used as-is. If the API returns a "not found" error, that usually means the player is nicked — add the mapping and re-add the player.

## Nick Mappings Persist

All nick mappings are saved locally and persist between sessions. You only need to add each mapping once.

---