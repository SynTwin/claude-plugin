---
name: check-room
description: Runs a room check yourself, as often as the owner likes - synthetic visitors from the room's audiences ask their questions through the real room, you judge each reply with syntwin's criteria, and the owner gets a list of what the room needs. Use when the user asks to check, test, or benchmark a room, wants to know what a room is missing before visitors come, or has used up the room's checks in the app this week.
---

# Check a room

You play the room's visitors, then judge the twin's replies with the criteria `get_room_check` returns, the same ones syntwin's own check follows. The result is a list of what the room needs, never a score. It stays in this chat: the app shows only the checks it ran itself (`start_room_check`, 3 a week).

## Process

1. Find the room with `list_deployments`. Its chat must be on and it must be open to visitors (`availability` `open`); a closed room refuses every check conversation, so ask the owner to open it, or to confirm the twin's name when `availability` is `twinUnnamed`, first.
2. Read `get_room_check`: its `audiences`, the latest check's `questions`, and `criteria`. Without audiences, call `suggest_room_check_audiences` and read again until `suggestingAudiences` is false. Show the owner the audiences and let them change them; audiences the owner already named, such as in the request, replace them.
3. Ask the latest check's questions again, each with its `followUpText` where it has one, so the owner sees what their changes fixed. Write new ones with the criteria only when there are none, the audiences changed, or the owner asks. Don't read the room's sources before writing them.
4. Read what the twin has besides the conversation, once: the room's instructions with `get_deployment`, the twin's own with `get_twin_instructions`, and the owner's name, role and company with `get_profile`. The criteria count all of these as its instructions.
5. For each question, start its own conversation with `start_conversation` with `roomCheck: true` and the room's language, and send the question unchanged with `send_conversation_message`. For a question marked `followUp`, send its `followUpText`, or write a follow-up from the twin's reply, as the criteria say, when it has none. End with `end_conversation`, then judge the conversation right away: it's deleted an hour after it starts.
6. Judge with the criteria. `get_conversation` returns the conversation's `checkTranscript`: every message and every tool the twin used, with what each returned. Without a `checkTranscript`, the question is an error: don't judge it. Check every specific the criteria say needs support; what the visitor said, general knowledge and what the instructions say about the twin, the owner or the room don't:
   - In the transcript's tool results or the twin's instructions, it's supported.
   - Material the twin held without searching isn't in the transcript. Find a specific only a source states with `search_knowledge`: a passage it returns that states the specific is enough. For more context, read the source with `get_source`, or a file's text with `get_source_text`. It's supported when the room could use that source and may tell visitors what it says: in `list_deployment_source_access` its `status` is `ready` and its `resolvedAccess` is `mention`; for a team source, in `list_deployment_team_source_access`, `ready` is true and its `access` is `mention`. A source the room has as `context` only, or one still processing, doesn't count. Say in the reason that you found it in the source, not in what the twin had.
   - Anything else is invented.
7. Report each question with its verdict and a one-line reason, then the merged needs, each marked as material or instruction. Offer to fix a need: a source to add with `create_source`, or an instruction to change with `update_deployment`. Change nothing before the owner agrees.

## Notes

- Check conversations preview the room: they don't count as visits, a connected service's tool that might change something, such as booking, isn't called, they can't be continued, and they're deleted an hour after they start.
- Each reply uses the owner's credits, like their own tests in the app. Say how many conversations you'll run before you start.
- A tool result saying a call wasn't made because this is a room check stands for the request having gone through; the criteria say how to judge it.
