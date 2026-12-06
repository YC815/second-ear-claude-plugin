# second-ear for Claude

Read your [second-ear](https://2ndear.tschool.cc) lecture notes, transcripts and course materials inside Claude. second-ear records classes and turns them into notes; this plugin lets Claude review a lecture with you, answer questions about it, and build study guides across a whole course.

## What's included

- **MCP connector** `second-ear` (`https://2ndear.tschool.cc/api/mcp`): read-only tools
  - `list_projects`: your courses and how many recordings each has
  - `list_sessions`: recordings, newest first
  - `get_session`: one lecture's notes and/or transcript
  - `get_material`: pages from a lecture's attached textbook or slides
  - `search`: keyword search across all notes and transcripts
- **Skills**
  - `lecture-review`: review, summarize or quiz yourself on one lecture
  - `exam-prep`: study guide and practice questions across several lectures

## Requirements

- A second-ear account (invite-only for now).
- Cloud sync turned on in second-ear settings. Recordings marked local-only are never uploaded and Claude can't see them.

## Recording consent

second-ear records other people, usually a teacher or speaker and sometimes classmates. Before recording, users must get the speaker's consent under their school's, company's or venue's rules, and tell other participants when required. This is required by [second-ear's Terms of Service](https://2ndear.tschool.cc/terms) (Article 5), and recording or sharing someone's private conversation without consent may be illegal. Users who break this rule can have their account suspended (Article 11).

The same rules apply when lecture content is read through Claude: notes and transcripts are for the user's own study, and sharing them publicly requires the speaker's consent (Article 6).

This plugin does not record anything. It only reads recordings the user already made and chose to sync.

## Setup

1. Install the plugin.
2. When Claude first uses a second-ear tool, sign in to second-ear and approve access on the consent page.
3. To revoke access, open second-ear settings → Connected AI tools.

## Privacy

The connector is read-only: it cannot create, change, delete or share anything. Access uses OAuth 2.1 with a 15-minute access token. Turning off cloud sync revokes every AI tool's access. See the [privacy policy](https://2ndear.tschool.cc/privacy).

## Example prompts

- 幫我複習上週三的線性代數，先講老師強調的重點
- Quiz me on today's statistics lecture
- 整理期中考範圍（第 3 到 8 週）的讀書指南，最後附練習題
