# v_nametags
# nametags

Nametags with marked & affiliated players, a custom affiliate color, own-nametag toggle and player-set nicknames.

## Install
1. Drop the `nametags` folder in your resources and run `install.sql` on your database.
   (Updating from the first version? No SQL needed: the height/age columns are added automatically on start.)
2. Make sure `oxmysql` starts before it, then add `ensure nametags` to server.cfg.
3. Give admins the reset permission: `add_ace group.admin nametags.admin allow`
4. Works with qbx_core, qb-core, ESX or standalone (auto-detected; see `config.lua`).

## Use
- `/nametags` – open the manager
- `/mark [id]`, `/affiliate [id]`, `/unmark [id]` – quick list edits
- `/tognames` (or `/togglenametags`) – hide/show all tags for yourself (remembered between sessions)
- `/nickname [name]` – set or change your nickname, `/nickname` on its own removes it (also in the menu's Settings tab)
- `/resetnickname [id | identifier]` – admin: clear a player's nickname (and unlock it if `LockAfterSet` is on)

Tags show as `First 'Nick' Last [ID]` (or `First Last [ID]` with no nickname), with a smaller
`Age range | Height` line underneath that each player picks in Settings (`Config.Details`).
Colors: white for everyone,
red for players you marked, and your affiliate color for affiliates. Lists are private per character.

## Exports (server)
- `exports.nametags:GetNickname(src)`
- `exports.nametags:GetDisplayName(src)`

Opening `html/index.html` in a normal browser shows a demo preview with sample data.
