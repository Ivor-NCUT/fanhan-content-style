# Content style agent entry

Read `context-os.json`, then this repository's `SKILL.md` before writing in Fanhan's voice. Existing Skill sync, source and rights rules remain in force.

- For talking-head video editing with static bilingual captions and a persistent title, route to `skills/fanhan-talking-head-edit/SKILL.md`. Use Aliyun Bailian CLI for ASR and the local ffmpeg pipeline (ChatCut is retired), deliver the three requested outputs, and preserve reproducible local project assets. Do not add caption animation or sound-effect production. Choose this branch by video deliverable, and the podcast branch by audio deliverable; pure editing does not need the writing corpus, private Context OS lookup or Humanizer rewriting.

- For podcast audio/video editing, shownotes or Feishu delivery, route through `SKILL.md` to `skills/podcast-editing-fanhan/SKILL.md`. Use the supplied recording and current ChatCut state; the writing corpus, private Context OS lookup and Humanizer rewriting are unnecessary for audio-only editing. Load writing context separately only when drafting new text. Reuse existing edited audio for writing or delivery requests; the child Skill defines the document layout and verification.

- This public repository owns how to write, not current personal or business facts. For a Fanhan writing task, read only the relevant verified `public/` files from private `Ivor-NCUT/all-about-fanhan` when access is authorized. Use `internal/` only for an explicitly internal output; never copy it, daily notes, candidates, source IDs, or private links into this repository or a public artifact.
- If private context is unavailable, ask for the facts needed for the specific output or work from user-provided facts. Do not treat old corpus examples as current business truth.
- When the output needs visual composition, discover `Ivor-NCUT/fanhan-design` through `context-os.json` and invoke its `SKILL.md`. Pure writing needs no design install.
- Change the writing rules and approved examples here. Update the shared contract only when all three manifests and their agent instructions remain consistent. GitHub remote operations use `gh` / `gh api`.

- For candidate recommendation Xiaohongshu posts, use `skills/candidate-recommendation-xhs/SKILL.md`: anonymized title/body, large-type SVG/PNG cover, byte-identical approved service image. This template branch does not require the full writing corpus or fresh design generation. Never commit candidate source material.
