# Keyboard shortcuts

## Global

| Key | Action |
|---|---|
| `Tab` or `1-5` | Switch tab |
| `↑ ↓ PgUp PgDn Home End` | Navigate the list |
| `Space` | Toggle selection on current row |
| `A` | Select all visible rows |
| `N` | Select none |
| `/` | Live search (`Enter` keeps the filter, `Esc` clears) |
| `F` | Cycle status filter: All, Cloud, On-prem, Pending |
| `S` | Cycle sort column |
| `D` | Flip sort direction |
| `R` | Reload current tab from the service |
| `Esc` | Cancel a load or operation in progress |
| `W` | Disconnect Exchange Online and Graph sessions |
| `?` | Open help |
| `Q` | Quit |

## Conversion

| Key | Action |
|---|---|
| `C` | Convert selection to cloud-managed SOA |
| `O` | Convert selection back to on-prem-managed SOA |

## Groups tab only

| Key | Action |
|---|---|
| `V` | Forward audit selected groups. Checks AD membership against Entra and flags nested groups plus members that would be dropped. Windows and RSAT required. |

## Import and export

| Key | Action |
|---|---|
| `E` | Export current view to CSV |
| `I` | Import a CSV or TXT file to select objects by identity |

## Confirmation prompts

Hazardous operations ask for a typed word:

| Operation | Word to type |
|---|---|
| Roll back groups or contacts with cloud-only members | `ROLLBACK` |
| Enable tenant-wide cloud default | `ENABLE` |
| Disable tenant-wide cloud default | `DISABLE` |
