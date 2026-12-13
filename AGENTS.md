# MAMA · association membership

For MAMA registration, member service, administrator actions and verification, start with the [agent operating skill](skills/operate-mama/SKILL.md).

| Task | Start here | What to verify |
| --- | --- | --- |
| Membership | [Application](register.html) → [submitForm](mama.js) → `mama_members` | Confirm the inserted application ID and attachments individually. The student option and [schema snapshot](supabase_setup.sql) disagree on accepted types. Recheck the target schema before changing either. |
| Login and profile | [Member view](member.html) and [recovery](reset-password.html) | Use a test mailbox. Reopen the exact member after saving. |
| Decisions and invoice files | [Admin view](admin.html) and [member view](member.html) | Confirm status and file visibility in each role. Keep existing `records/` documents outside the map. |
| Site copy | [Home](index.html), [news](news.html), [styles](mama.css) and [translations](mama.js) | Check all languages. `submitContact` changes local feedback only. |

The setup SQL identifies a shared backend. Confirm each page's actual target before auth, storage or database work. Keep membership tables and access separate from other applications. Run `node --check mama.js` and test changes with fixtures. A local HTML page can still contact a live service.

## Find and maintain the map

Start with [aoci.txt](aoci.txt). Try `git grep -i -F -m 8 -e 'mama_members' -- aoci.code.txt`. Prefix each filename with its preceding `===/<repository>/…/===` directory. F gives purpose, R links related files, A lists interfaces and S flags constraints. Confirm the source and its tests in this revision.

Run `aoci --repo . check` with AOCI 0.2.0-rc13 after edits. Use the checkout's MCP `aoci_rules`, `aoci_maintain` and `aoci_update_entry` for drift. Review scope or observed files when requested. Verify again and commit the index and formal baseline alongside the source. Keep host paths and local runtime state out of Git.
