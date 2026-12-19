# Changelog

## 0.44.0 — 2026-12-19

### Added
- Model list on the empty chat: one tap loads a model and the chat is ready.
- Side panel on the right (swipe left or the slider symbol): sampler presets, own presets, temperature, Top-P, Top-K, Min-P, repeat penalty, answer length, context, threads, MoE switches.
- Own presets save sampler, answer length and system prompt under a name.
- Model name above the chat; tap it to switch models.
- Model support from llama.cpp 1.2.0, including Qwen4 MoE (Qwen4-35B-A3B).
- Expert streaming for Qwen4 MoE, Qwen3-Next, DeepSeek V2 to V4.1, Kimi, GLM-5, ERNIE 4.5 MoE, Granite MoE, Phi MoE and further MoE families.
- Expert streaming for model files whose experts are stored with combined gate and up weights.

### Changed
- Inference engine updated from llama.cpp b10015 to 1.2.0.
- The welcome dialog on first start is removed.
- The add-model dialog is shortened; choices are "Copy" and "Use in place".

### Fixed
- Models added with "Use in place" failed to load when expert streaming was active.

## 0.43.0 — 2026-09-06

### Added
- Phone temperature shown next to the free-memory figure in the sidebar, turning amber at 75°.

### Changed
- "Run huge models" skips low-weight routed experts on cache misses: 6.3 tokens/s instead of 4.9 on a 23 GB Qwen3.5-35B-A3B.
- Expert skipping applies only to "Run huge models", because replies then vary slightly between runs.
- The app reports its workload to the processor per token, so the fastest cores stay available during generation.
- Settings reduced from 86 controls in 13 cards to 18: the four Setup choices plus six settings no preset covers.
- The top bar is removed; the conversation starts at the top of the screen.
- The sidebar button row wraps instead of being cut off; assistant and user names move into "This chat".
- The largest model weights stay pinned in memory again; the higher limit is tested once per device.
- The local API server has its own page again, next to backup.

### Removed
- Brave Search; the built-in browser remains the default and SearXNG remains available.

## 0.42.0 — 2026-09-05

### Added
- German translation completed: Help page, all menu choices and the sidebar.
- Translations are checked for missing entries, obsolete words and mismatched placeholders before each build.

### Fixed
- Menus no longer show a numeric ID such as "Mode: 2131755469" instead of their label.

## 0.41.0 — 2026-09-05

### Added
- Import of models split into several files: select all parts in the file picker and choose "Import a copy".
- Split models of GLM-4.5, Llama 4, dots.llm1 and MiniMax can now be used.
- MiniMax M2 chat format support.

### Changed
- Importing a single part of a split model is refused with an explanation of what to do.

## 0.40.0 — 2026-09-05

### Added
- Fifty starter cards in six groups: urban survival, wilderness, tech, repair and build, everyday life, and people.
- Cards for safety-critical topics state their limits, such as when to call an ambulance or an electrician.
- Four reply levels above the message box (Fast, Normal, Thorough, Maximum), each showing its maximum duration.
- Fast answers without reasoning or web lookup; the thinking budget is enforced for all levels.
- Each model shows the speed it last reached on the device, marked as outdated when its settings change.

### Changed
- The list of models that run larger than memory now names Ling, Ring, GLM-4.5, OLMoE, Llama 4, Hunyuan MoE, dots.llm1 and MiniMax M2.
- A 45 GB model runs on a phone with 23 GB of memory.

### Removed
- RPG mode; its chats are deleted on first start, ordinary chats, cards and models are kept.

## 0.39.0 — 2026-09-01

### Added
- German interface language, selectable under "App language" in the system settings.
- Interface texts are translatable: 613 strings, with untranslated lines falling back to English.

## 0.38.0 — 2026-09-01

### Changed
- Settings open on four choices: device usage, reply style, allowed topics and web lookup.
- Each settings choice shows its cost; "Show every setting" restores the full page and hand-tuned values show as "Custom".
- Web lookup is offered only for questions whose answer changes over time, such as news, prices or office holders.
- Adventure turns repeat only changed character values instead of the whole sheet, so the story continues faster.
- Expert streaming supports eight more MoE architectures, including GLM-4.5/4.6, Ling 2.0/3.0, Llama 4, MiniMax-M2, dots.llm1, Hunyuan and OLMoE.

### Fixed
- A stray dash no longer appears under every adventure turn.

## 0.37.0 — 2026-08-23

### Added
- First start names the model families that can run from storage and explains what happens with others.

### Changed
- Chats with tools enabled answer noticeably faster.
- Backup size is estimated without reading the whole history.
- Per-chat system prompt and format are reachable again under "This chat" in the drawer.
- The performance card shows "planned" until a model is loaded, then reports the actual setup.
- "Reset model" is renamed "Reset settings" and asks for confirmation.

### Fixed
- The Chat and RPG tabs no longer show a large letter in the background.
- The settings page Save button stores tool and local server settings.
- Replies no longer appear in another conversation after switching chats.
- Attaching or importing a file during a reply no longer disables Stop or starts a second turn.
- Changing context size or threads on a large loaded model no longer blocks reloading it.
- Short greetings no longer trigger a web lookup in chats set to short replies.
- Search results no longer overflow Chinese, Japanese and Korean conversations.
- Large text attachments no longer crash the app when a chat is reopened.
- A failed restore no longer deletes the restored files.
- Story mode no longer rolls dice for ordinary actions or for unsent turns.
- Dialogue starting with "Do you…" no longer disappears or freezes the story.
- A knocked-out character is shown as down instead of lightly hurt.
- The NPU card shows a size instead of a placeholder.
- Back from Help returns to the previous screen; the first-run tip names a working gesture.
- Cooling down no longer restores full memory use for a backgrounded app.
- Crawling respects "Disallow: /" in robots.txt.
- Redirects no longer forward the search API key to another site.
- Research with several queries no longer times out.

## 0.36.0 — 2026-08-15

### Changed
- Chats with web search on answer much faster: work before each answer drops by about seven eighths.
- Model cards describe the actual file; files far too small for their name are labelled accordingly.
- The web-search switch states that every message is looked up until it is turned off.
- Starting an adventure shows a progress line and bar.
- Vision add-on files are shown indented and dimmed under their model.
- The RAM button also frees the browser engine left over from web searches.
- Backup import states that importing the same backup twice creates duplicates.

### Fixed
- Vision model cards no longer claim the app is text-only.
- A running model no longer warns that it needs more memory than is free.
- Photos no longer stutter the chat while scrolling.
- Chinese, Japanese and Korean chats no longer stop at a third of the usable context.
- Private-network protection covers modern router address ranges and carrier ranges.

## 0.35.0 — 2026-08-11

### Added
- Models larger than free memory load and read from storage, labelled "slow · reads from storage".
- RAM button in the top bar that unloads the model and reclaims memory from other apps after confirmation.

### Changed
- The RAM button reports the memory actually freed, about 0.5 GB extra on a 24 GB phone with fifteen background apps.

## 0.34.2 — 2026-08-10

### Changed
- Opening the model list does less background work.

## 0.34.1 — 2026-08-10

### Changed
- Model list entries are collapsed to name and key facts; tapping expands details and a load button.
- Tapping a model no longer loads it; loading requires an explicit action.

### Fixed
- Reasoning blocks no longer leak into replies when a model restarts its thinking.
- Greetings no longer trigger a web search.

## 0.34.0 — 2026-08-10

### Added
- Model cards show labels for weight format, size, vision, storage streaming and linked files.
- The loaded model shows the processor it actually runs on.
- Label styles distinguish running model, abilities, properties and warnings, always with text and not colour alone.

### Fixed
- A loaded model no longer labels itself "runs from storage".
- Restored adventures keep the record of what the model was told on each turn.

### Removed
- Guessed CPU/GPU labels on models that are not loaded.

## 0.33.2 — 2026-08-10

### Changed
- The acceleration badge shows what the engine actually uses instead of a guess.
- NPU descriptions state that the NPU must be chosen manually: faster prompt reading, slower writing.
- The model list memory figure matches the memory the load will actually use.
- Performance line and diagnostics report show the effective settings, not the requested ones.
- Diagnostics report includes memory watchdog readings.

### Fixed
- A model on the NPU is no longer badged "CPU".
- MoE models are no longer refused against a cache size the engine does not use.
- Linked models are no longer stuck on the CPU.
- Downloads resume after interruption instead of starting over.
- Downloads are no longer corrupted when a server ignores a resume request.
- Expert streaming is no longer announced for models that will not stream.
- Drawer buttons and counters stay readable at the largest text sizes.
- An adventure's opening turn is recorded as sent.

## 0.33.1 — 2026-08-09

### Fixed
- MoE models that fit in memory are no longer described as streaming, and the memory check uses the correct size.

## 0.33.0 — 2026-08-09

### Added
- Model download from a link: Drawer → GGUF → From a link; interrupted downloads continue.
- "Use where it is" option links a GGUF without copying it; deleting it from the library keeps the file.
- On-device dictation on Android 12 and newer; the "+" menu shows whether a speech service is used.
- Token counter while the model writes.

### Changed
- Linked models keep their original file name for vision pairing and tuning.
- The progress percentage shows only prompt reading: "reading the conversation · 42 %".
- Adventures no longer re-read the whole story every round.
- Memory pressure is measured directly while the app is in use.
- The app registers as a game so the system grants higher CPU and thermal limits.

### Fixed
- Restoring a backup no longer resets the SearXNG address and network switches.
- Long menus open next to their button at large text sizes.
- Two dialogs no longer cut off their text.
- Composer buttons scale with the text size.
- Very small models are no longer mistaken for vision add-ons.

## 0.32.0 — 2026-08-03

### Added
- Help opens with how large models run from storage and which families support it.
- The library explains that streamed models are not limited by file size and take seconds per word.

### Changed
- Vision models pair with their projector by file name as well as internal name.
- Differing parameter counts in names, such as 30B and 8B, rule out a vision pairing.
- Vision models without an imported projector name the missing file.
- Deleting a projector updates the Vision label immediately.
- Memory warnings say what is too big, by how much, and which option helps.
- "Resident" is replaced by "in memory".

### Fixed
- A single projector is no longer attached to an unrelated model.
- Qwen3-VL MoE models stream their experts again instead of taking 83 seconds per image.
- Models are no longer admitted for streaming and then loaded whole.
- Re-selecting the loaded model no longer fails the memory check.
- A refused load no longer reports that nothing is loaded.
- Image markers no longer stay in the history, so later turns see images correctly.
- About 200 MB is no longer written to storage after every reply.
- Web search defaults to the built-in browser as documented.

### Removed
- Leftovers of removed features: prompt-mode switch, active-card indicator, an obsolete drawer row, CPU/GPU badge and adventure re-roll.

## 0.31.0 — 2026-08-02

### Added
- Web search through the system browser engine, with no server, account or API key needed.
- Human-verification pages appear in the app for the user to answer; the answer is remembered for a while.

### Changed
- Search pages load with scripts and cookies; third-party cookies and images are blocked.
- Self-hosted SearXNG is optional instead of required.

### Fixed
- "Web search" also enables the crawler.
- Local addresses such as 127.0.0.1 explain that they only work while the phone is connected to that computer.

## 0.30.2 — 2026-08-02

### Added
- A dismissible note above the model list explains that MoE models need not fit in memory.

### Fixed
- Dialogs follow the system text size.
- Long labels wrap instead of being cut at large text sizes.
- Web lookups use the current date instead of the model's training year.
- "Hello" no longer triggers a web lookup.
- The vision add-on warning appears only when a photo is refused.
- Scanned PDFs suggest photographing the page for a vision model.
- RTF attachments no longer start with font and style tables.

## 0.30.1 — 2026-08-01

### Changed
- The About screen credits eVersor-HN.

### Fixed
- Vision models are no longer refused and permanently marked text-only; the label is repaired on the next start.
- The Vision label appears before the first load.

## 0.30.0 — 2026-08-01

### Added
- Web search: the model searches before answering when "Web search" is on in the + menu.
- "Research" runs several searches, opens the most relevant results and hands the model a numbered set of sources.
- Answers cite numbered sources.
- Lookups appear as cards with tool, summary and sources; failures are marked in red with a reason.
- Crawler that follows the most relevant links, with three breadths.
- Help section on self-hosted SearXNG.

### Changed
- Replies reuse earlier context: 914 of 1002 tokens reused on a four-turn chat, two turns from 23 to 12 seconds.

### Fixed
- Tool requests are no longer ignored when the reply contains other text.
- Self-hosted search servers over plain HTTP are reachable.
- Vision add-ons are no longer attached to unrelated models, and refusals are explained.
- Research results no longer exceed the remaining context.
- The Adventure tab offers a way to start an adventure.

## 0.29.0 — 2026-07-29

### Added
- Photo input for vision models, including HEIC and WEBP; photos are scaled down before processing.
- Vision models pair automatically with their projector file by name.
- Text extraction from PDF, Word, Excel, PowerPoint, OpenDocument, RTF and EPUB files, on the device.
- Unreadable files, such as scanned PDFs or old .doc/.xls/.ppt formats, are reported as such.

### Fixed
- Replies no longer stop after the model's reasoning.
- Reasoning is folded into "▸ Reasoning" again.
- Attached pictures reach the model.
- The attachment bar no longer says "nothing is inserted automatically" for photos.

## 0.28.0 — 2026-07-29

### Added
- Adventures are played by typing actions; risky actions trigger a die roll, and shaking the phone keeps it tumbling.
- Realism switch per character card for characters with their own moods and motives.
- Free memory display in the drawer and a "Free" button that unloads the model.
- Each model shows the free memory it needs, in red when not available.
- "Skip cold experts" option: about two thirds fewer storage reads on large models, off by default.

### Changed
- Text keeps a readable, centred width on tablets, foldables and large screens.
- Adventure setup tiles have equal size and centred labels.
- Character sheet attributes are folded behind one heading.
- Help covers memory requirements, realism and the new RPG.
- Diagnostic logs no longer contain anything that could reveal typed text.

### Fixed
- MoE models of 20 GB or more load again instead of being refused.
- Large models no longer get slower over time due to wrong memory tuning.
- The die is no longer thrown again when reopening or scrolling a story.
- An oversized chat, model entry or reply no longer makes the app unusable.
- Opening the drawer no longer stutters.

## 0.27.1 — 2026-07-28

### Changed
- Follow-up replies reuse previous work when a conversation continues unchanged.

## 0.27.0 — 2026-07-28

### Added
- Reduced workload when the phone is hot or in battery saver; long replies are not auto-extended meanwhile.
- Stop button on the notification, keeping the text written so far.
- Settings asks to save unsaved changes when leaving.
- Settings → About shows the signing fingerprint of the installed app.

### Changed
- Tapping the notification no longer restarts the app.
- The RPG drawer uses the selected reading font; Chat | RPG tabs keep their size.
- The licence screen describes the optional NPU files and their toolchain.

### Fixed
- The app no longer closes when Android refuses background operation or a file is malformed.
- Protected values that failed to export no longer become unreadable after import.

## 0.26.0 — 2026-07-27

### Added
- Notes on models, with a suggested first note based on the name.

### Changed
- Newer model families load and chat correctly; large models no longer quit while loading.
- Reopening a conversation is near-instant, even with a large model.
- Inline math in replies renders as formulas.

### Fixed
- Drafts, conversation settings and story journals are stored protected on the device.
- Backups always restore, including older ones.
- Configured conversations, drafts and interrupted answers are no longer lost.
- Malformed model cards no longer freeze or crash the app; stories always reopen.

## 0.24.1 — 2026-07-26

### Added
- Tapping a character sheet value shows a short explanation.

### Changed
- Character sheet rows are regrouped into body and senses, mind and presence, combat, and perception and carrying.

## 0.24.0 — 2026-07-26

### Changed
- Settings reorganised: reply options in "Chat & replies", font under Appearance, screenshot blocking under Privacy.
- All settings apply immediately.
- RPG shows a quiet pulse while writing and hides chat controls; setup icons are monochrome.
- Reduce Motion covers adventures; dice results are announced to screen readers.
- Streaming uses less overhead; switching chats and app start are faster.

### Fixed
- Story text keeps its spacing when a turn finishes.
- World notes are deleted with their adventure and included in backups.
- Battery optimisation status updates right after granting the exemption.
- Battery and stability fixes for tool approval and low memory.

## 0.23.0 — 2026-07-25

### Added
- World notes for RPG, recalled by the game master when relevant.

### Changed
- RPG story text uses book-style line spacing and paragraphs.
- Streaming no longer slows scrolling and typing.
- Help covers running 20–30 GB models and their memory needs.

### Fixed
- RPG choice buttons no longer show tags like "[STR]".
- Very large models are less likely to be killed while loading.
- Lighter dice animation and an extra check when reading character cards.

### Removed
- The Code tab; existing chats are unaffected.
- Shell and file tools, and the permissions they required; web search, calculator and local API server remain.

## 0.22.1 — 2026-07-24

### Fixed
- The app is no longer killed when first loading a model much larger than RAM; verified with a ~24 GB model on a 24 GB phone.

## 0.22.0 — 2026-07-24

### Added
- Expert cache size adapts per device and model, and backs off under memory pressure or heat.
- "Force MoE expert streaming" option and a status line for streaming models.
- "+" menu for attach, dictation and web search, with new icons.

### Changed
- The Adventure tab is renamed RPG.

### Fixed
- A reply is shown only in the tab where it was started.
- A first message on the Code tab starts a code session.

## 0.21.0 — 2026-07-23

### Added
- MoE models larger than RAM, such as Qwen3-30B-A3B, stream their experts from storage when needed.
- Adventure mode with a game master, shake-to-roll d20, character sheet and story chronicle.
- Dictation in the composer.

### Fixed
- Large MoE models are no longer killed by the system while loading.

## 0.18.0 — 2026-07-20

### Added
- Code tab with its own sessions and a coding style that continues until the answer is complete.
- Projects that group code sessions and link to a folder on the phone.
- Project folder browser; the model can read and write project files.
- Code from replies collected as named files to copy, save or keep as snippets.
- Snippets that can be inserted into any session.
- Code quick-starts for small tools, security work and code fixing.
- Syntax highlighting in chat and code.
- User name setting, used by the model, in `{{user}}` and on own messages.

### Changed
- Fullscreen layout with a fixed Chat | Code bar; the menu opens with a swipe.
- Three behaviour presets (Unrestricted, Restricted, Natural), Unrestricted by default.

### Fixed
- Large models are no longer killed in the background.
- Character cards no longer repeat their name in the greeting.

### Removed
- The two role-play presets.

## 0.17.1 — 2026-07-19

### Changed
- Optimised ARM routines are used for large models based on free memory instead of a 4 GB limit.
- Reply length and language instructions stay at the end of the prompt for all model families.
- The Unrestricted preset is shorter and phrased as instructions.
- Behaviour presets can be chosen when a chat starts; the full editor is in Settings → Input freedom.
- Adventures keep the selected preset and follow the reply-language setting.

### Fixed
- The app no longer closes while importing a large model.
- Deleting a chat during a reply no longer closes the app.
- Long replies no longer change typeface and size mid-answer.
- Short swipes open the menu reliably.
- Download verification instructions show the current fingerprint and file name.

### Removed
- The separate Prompt button in the menu.

## 0.17.0 — 2026-07-19

### Added
- Twenty-one built-in characters in General and Cyberpunk collections, with imported cards in Custom.
- Reply language setting: Automatic, English, German, Spanish, French or Portuguese.
- Natural reply length as default, with automatic continuation; Short, Medium and Long remain.
- Startup model setting: last used or a pinned model.
- Full licence texts for bundled open-source components under Settings → About.

### Changed
- A character card's opening message stays part of the persona; `{{char}}` and `{{user}}` are filled in.
- Replies hitting the length limit finish their sentence.
- Stop keeps the reply, and Continue resumes it.
- Model loading progress appears in a compact dialog.
- The card list opens collapsed.
- Deleting every chat leaves none; the next message starts a new conversation.
- New app icon: a brain drawn as a circuit board.
- Models run on CPU or GPU, whichever measures faster on the device.

### Fixed
- Backups keep per-chat settings, adventures, personas, reply lengths and reply variants.
- Deleting a chat removes all its data, including alternative replies.
- Long generations no longer stall with the screen off.
- Large or crafted character cards can no longer break the app or alter its instructions.
- The app no longer crashes after long use on Android 15.
