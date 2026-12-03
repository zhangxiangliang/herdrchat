## [1.27.9](https://github.com/zhangxiangliang/herdrchat/compare/v1.27.8...v1.27.9) (2026-12-03)


### Bug Fixes

* a diff in a Feishu card shows its lines, not a list of empty dots ([04d1e4e](https://github.com/zhangxiangliang/herdrchat/commit/04d1e4e3f09b5ddad39671cdd4b4f61b5bde6da7))

## [1.27.8](https://github.com/zhangxiangliang/herdrchat/compare/v1.27.7...v1.27.8) (2026-12-02)


### Bug Fixes

* a log here larger than the longest string is still read ([17ae698](https://github.com/zhangxiangliang/herdrchat/commit/17ae6989316d0e975b5d5d9d01ac71f3e445aa4c))

## [1.27.7](https://github.com/zhangxiangliang/herdrchat/compare/v1.27.6...v1.27.7) (2026-11-23)


### Bug Fixes

* Codex that resumed a named thread is read from that thread's log ([282c23c](https://github.com/zhangxiangliang/herdrchat/commit/282c23c467fd7ccc5a7ca9e5284f5d6cf154cc34))

## [1.27.6](https://github.com/zhangxiangliang/herdrchat/compare/v1.27.5...v1.27.6) (2026-11-23)


### Bug Fixes

* a hook request left behind is not taken as open when its pid is used again ([968b33c](https://github.com/zhangxiangliang/herdrchat/commit/968b33c49a94460b87eb99b98dce78a4e8d85b20))

## [1.27.5](https://github.com/zhangxiangliang/herdrchat/compare/v1.27.4...v1.27.5) (2026-11-23)


### Bug Fixes

* a shell command run with "!" in Claude Code is answered with its output, not the screen ([60d9731](https://github.com/zhangxiangliang/herdrchat/commit/60d97312d0faf53eba1a18cb0963c50902c9eb6e))

## [1.27.4](https://github.com/zhangxiangliang/herdrchat/compare/v1.27.3...v1.27.4) (2026-11-23)


### Bug Fixes

* a message hc holds for a draft is said to be held, not called undelivered ([e09c0f9](https://github.com/zhangxiangliang/herdrchat/commit/e09c0f9f8b3ca9709141c5a87ad6661e11d10e02))

## [1.27.3](https://github.com/zhangxiangliang/herdrchat/compare/v1.27.2...v1.27.3) (2026-11-23)


### Bug Fixes

* an agent a launcher runs under a wrapper (op run) is known as that agent and read ([5e3f3a3](https://github.com/zhangxiangliang/herdrchat/commit/5e3f3a3a6e6bdabe6ca85b71382ad81dc6457315))

## [1.27.2](https://github.com/zhangxiangliang/herdrchat/compare/v1.27.1...v1.27.2) (2026-11-19)


### Bug Fixes

* a turn Claude Code ends while a background agent runs is posted, though hc still says it works ([b615689](https://github.com/zhangxiangliang/herdrchat/commit/b615689a0c4e3c173fad57bbdbb16c6cdd935abc))

## [1.27.1](https://github.com/zhangxiangliang/herdrchat/compare/v1.27.0...v1.27.1) (2026-11-18)


### Bug Fixes

* a command Claude Code runs itself is answered with what it printed, not the screen ([a8e374f](https://github.com/zhangxiangliang/herdrchat/commit/a8e374fd04dc7d0edd72516daf8920d052baf857))

# [1.27.0](https://github.com/zhangxiangliang/herdrchat/compare/v1.26.0...v1.27.0) (2026-11-17)


### Features

* an agent starts through the project's own launcher ([a296889](https://github.com/zhangxiangliang/herdrchat/commit/a296889ac1e89f065cdc677e8fa10973a31a230a))

# [1.26.0](https://github.com/zhangxiangliang/herdrchat/compare/v1.25.1...v1.26.0) (2026-11-17)


### Bug Fixes

* the form has no shell, and its folders go home first ([b09cbb1](https://github.com/zhangxiangliang/herdrchat/commit/b09cbb17ee16e88accddd4e7444008c083aa81e3))


### Features

* herdrchat runs nothing but hc ([c6fa016](https://github.com/zhangxiangliang/herdrchat/commit/c6fa016a360bdde052abff11b8e5e940f8015711))
* the form shows what applies, and its folder is picked ([d6836e8](https://github.com/zhangxiangliang/herdrchat/commit/d6836e8b4ab790fd59da745b8f867b0c91a27e58))

## [1.25.1](https://github.com/zhangxiangliang/herdrchat/compare/v1.25.0...v1.25.1) (2026-11-17)


### Bug Fixes

* a terminal with no agent gets no room ([01c8f46](https://github.com/zhangxiangliang/herdrchat/commit/01c8f464a79eecde43d8cef1b95add01e553d8c4))

# [1.25.0](https://github.com/zhangxiangliang/herdrchat/compare/v1.24.0...v1.25.0) (2026-11-17)


### Features

* a form starts a terminal, here or on a machine over a link ([5229a43](https://github.com/zhangxiangliang/herdrchat/commit/5229a43904a7f60ac782368ad8371efbf1557074))

# [1.24.0](https://github.com/zhangxiangliang/herdrchat/compare/v1.23.0...v1.24.0) (2026-11-17)


### Features

* the overview leaves out a terminal with no agent ([5313ab4](https://github.com/zhangxiangliang/herdrchat/commit/5313ab4ab9c30518cef580aec40193447f9f5850))

# [1.23.0](https://github.com/zhangxiangliang/herdrchat/compare/v1.22.0...v1.23.0) (2026-11-17)


### Features

* the overview is grouped by machine again ([bb10545](https://github.com/zhangxiangliang/herdrchat/commit/bb1054552c431a75b0f539a5e0247506fa57ba85))

# [1.22.0](https://github.com/zhangxiangliang/herdrchat/compare/v1.21.0...v1.22.0) (2026-11-17)


### Features

* every group of the overview is a table, and a cell wraps ([9414b33](https://github.com/zhangxiangliang/herdrchat/commit/9414b33a56e3a58d846a99b6f1c700f3f9de70fe))

# [1.21.0](https://github.com/zhangxiangliang/herdrchat/compare/v1.20.1...v1.21.0) (2026-11-17)


### Features

* the overview is grouped by session ([c7d3502](https://github.com/zhangxiangliang/herdrchat/commit/c7d35029dbfca31742a17e0ed6d25588864a2837))

## [1.20.1](https://github.com/zhangxiangliang/herdrchat/compare/v1.20.0...v1.20.1) (2026-11-17)


### Bug Fixes

* a group has one bot tag, "herdr" while live or "herdr-ended" ([68a4be6](https://github.com/zhangxiangliang/herdrchat/commit/68a4be632ed5014e7190e33d2b0b3edf80fb5889))

# [1.20.0](https://github.com/zhangxiangliang/herdrchat/compare/v1.19.0...v1.20.0) (2026-11-16)


### Features

* a new 📋 herdr topic asks you to pin it ([f0f9f14](https://github.com/zhangxiangliang/herdrchat/commit/f0f9f14ed3917e9d56c84153c4ea4146cd174860))

# [1.19.0](https://github.com/zhangxiangliang/herdrchat/compare/v1.18.0...v1.19.0) (2026-11-16)


### Features

* the bot no longer pins a Feishu group ([78d605f](https://github.com/zhangxiangliang/herdrchat/commit/78d605fcb62dc6b63ae87f14627c2267f5623b2d))

# [1.18.0](https://github.com/zhangxiangliang/herdrchat/compare/v1.17.0...v1.18.0) (2026-11-16)


### Features

* the overview puts what needs you first ([594b2e8](https://github.com/zhangxiangliang/herdrchat/commit/594b2e8fe82d5b53952ce223a70a092d98f2d817))
* two tags and two labels only, "herdr" and "herdr-ended" ([96ba12b](https://github.com/zhangxiangliang/herdrchat/commit/96ba12b37b881613ec0635e55fbfe40b6622df73))
* what looks like a secret is hidden before it is posted or logged ([801b699](https://github.com/zhangxiangliang/herdrchat/commit/801b699854aa14223dddbd2efb2912f653d5c13e))

# [1.17.0](https://github.com/zhangxiangliang/herdrchat/compare/v1.16.1...v1.17.0) (2026-11-16)


### Features

* every group is in one "herdr" label too, to keep them out of the message list ([e666dcc](https://github.com/zhangxiangliang/herdrchat/commit/e666dcc0868a81d44bd7ec0876e5915282276a05))

## [1.16.1](https://github.com/zhangxiangliang/herdrchat/compare/v1.16.0...v1.16.1) (2026-11-16)


### Bug Fixes

* an ended group always gets the bot's "ended" tag ([d7dfe27](https://github.com/zhangxiangliang/herdrchat/commit/d7dfe2714131cf6199a289bacd63bd247a274146))

# [1.16.0](https://github.com/zhangxiangliang/herdrchat/compare/v1.15.2...v1.16.0) (2026-11-16)


### Bug Fixes

* a "done" rings once, and is not kept waiting for you ([33d572b](https://github.com/zhangxiangliang/herdrchat/commit/33d572b91c80830cced42a04cfe2cf3b1479a55c))
* a log on another machine is read in pieces, so its newest lines are not cut ([5470bd2](https://github.com/zhangxiangliang/herdrchat/commit/5470bd2124c5b09e94b13b0be615711a659c5357))
* a read that fails on another machine posts no screen ([ea5b2f5](https://github.com/zhangxiangliang/herdrchat/commit/ea5b2f5db9f7eae3e49bcbd0a8ce1df04bb892da))
* what the bot sends to another machine is yours, not "From m1/ppid" ([c63c019](https://github.com/zhangxiangliang/herdrchat/commit/c63c0195c016908b56d94f7b68e96506a4ff8ae9))


### Features

* the overview rings for what needs you, and shows every room in a table ([ad2df49](https://github.com/zhangxiangliang/herdrchat/commit/ad2df498dd3c6c48e86c8fcc538c4ca8a264542a))

## [1.15.2](https://github.com/zhangxiangliang/herdrchat/compare/v1.15.1...v1.15.2) (2026-11-15)


### Bug Fixes

* every hint on how to own the bot says herdrchat pair ([692d11d](https://github.com/zhangxiangliang/herdrchat/commit/692d11d7bf8404196ed94797bec2a86e615e2de0))

## [1.15.1](https://github.com/zhangxiangliang/herdrchat/compare/v1.15.0...v1.15.1) (2026-11-15)


### Bug Fixes

* a message sent as a turn ends is the next turn's, not this one's ([e0d3e4f](https://github.com/zhangxiangliang/herdrchat/commit/e0d3e4f0ad09c004cbb72f7461d99c004fffc1f9))
* an overview too old to remove says it is old ([422b1c0](https://github.com/zhangxiangliang/herdrchat/commit/422b1c0419f19c6025cd8cb933eebface251f502))

# [1.15.0](https://github.com/zhangxiangliang/herdrchat/compare/v1.14.4...v1.15.0) (2026-11-15)


### Features

* /usage shows every account's limits, on every machine ([24fe266](https://github.com/zhangxiangliang/herdrchat/commit/24fe266eeaa2aea10e4cd81a34f88d3cd0ae289e))

## [1.14.4](https://github.com/zhangxiangliang/herdrchat/compare/v1.14.3...v1.14.4) (2026-11-15)


### Bug Fixes

* drops, marks and rings: what the bot shows holds up ([1dbc53c](https://github.com/zhangxiangliang/herdrchat/commit/1dbc53c68a069425abe69a1c402edb4a82a90055))
* Feishu dialog cards keep their question as the ring's quote ([1e99256](https://github.com/zhangxiangliang/herdrchat/commit/1e9925641801aa7db7bb96b2dc48afe25b573d76))

## [1.14.3](https://github.com/zhangxiangliang/herdrchat/compare/v1.14.2...v1.14.3) (2026-11-15)


### Bug Fixes

* a pin whose unpin failed is taken off later, not left for good ([b20e583](https://github.com/zhangxiangliang/herdrchat/commit/b20e58395b3ce2eb354260174cae78766c680d98))
* an agent that asks before it starts, or that you stopped, is not silent ([82a10db](https://github.com/zhangxiangliang/herdrchat/commit/82a10db9fe199e75951c4690504d49ac1dfe65ff))
* an OpenCode terminal reads its own folder's session ([5072582](https://github.com/zhangxiangliang/herdrchat/commit/5072582cf10291cb99a5404ab1c0aabee8ba5de6))
* Telegram shows *italics*, paths as code, and marks in a folded post ([c1e1010](https://github.com/zhangxiangliang/herdrchat/commit/c1e1010a2e6c88cfdb923205a8ee6d104888b81a))

## [1.14.2](https://github.com/zhangxiangliang/herdrchat/compare/v1.14.1...v1.14.2) (2026-11-14)


### Bug Fixes

* a new Pi session with nothing said yet is not an error ([1efc7aa](https://github.com/zhangxiangliang/herdrchat/commit/1efc7aa558b635fb8dee20c2a905e17582f293cb))
* an ended group says "ended" once ([6a6cfca](https://github.com/zhangxiangliang/herdrchat/commit/6a6cfca2ad9c7004188dd17f654fc0e19774e1f3))
* send an image Telegram will not take as a photo as a file ([c431e75](https://github.com/zhangxiangliang/herdrchat/commit/c431e7512808dd92a0ac5ac9acc5e4c8dafd4aeb))
* show a context under 1% with one decimal, not as 0% ([20d55d5](https://github.com/zhangxiangliang/herdrchat/commit/20d55d5ef52e46992bb4bf494d85ae4a6e0eeac5))

## [1.14.1](https://github.com/zhangxiangliang/herdrchat/compare/v1.14.0...v1.14.1) (2026-11-14)


### Bug Fixes

* a message an agent never starts on gets its screen, and Codex's box is emptied ([d3a1cbc](https://github.com/zhangxiangliang/herdrchat/commit/d3a1cbc342b3a7f13157ff955b586885edb7c44b))
* a new Claude session with nothing said yet is not an error ([9e31c4f](https://github.com/zhangxiangliang/herdrchat/commit/9e31c4f980ab26b35a48644c4653d624d5f3f9d5))
* post a terminal's last words and the ended notice in its room ([0ae3c81](https://github.com/zhangxiangliang/herdrchat/commit/0ae3c8104ab2052fb93a5186eba9b7f1d21bf658))
* post only what came on the screen after your message ([94def71](https://github.com/zhangxiangliang/herdrchat/commit/94def7187f79cbb21e4c6631b6b48b55a06749d5))
* quote a post by its first line, not by its footer ([34b5194](https://github.com/zhangxiangliang/herdrchat/commit/34b51949af5e952e8b1deda578e0bd5ed1d1ce4e))
* ring "done" only for an answer, and keep what a click picked on its card ([2303511](https://github.com/zhangxiangliang/herdrchat/commit/2303511dad82f80b2192db7dd09e2a57c7edc587))

# [1.14.0](https://github.com/zhangxiangliang/herdrchat/compare/v1.13.0...v1.14.0) (2026-11-14)


### Features

* tell two pi in one folder apart, with herdrchat's Pi extension ([723f627](https://github.com/zhangxiangliang/herdrchat/commit/723f62738c474667a7539324760a8187de9e75b7))

# [1.13.0](https://github.com/zhangxiangliang/herdrchat/compare/v1.12.0...v1.13.0) (2026-11-14)


### Features

* mirror Pi, from its own session log, with Zhipu's plan limits ([9fc8ee8](https://github.com/zhangxiangliang/herdrchat/commit/9fc8ee88408b794cb64de57e97f8a180875f44c0))

# [1.12.0](https://github.com/zhangxiangliang/herdrchat/compare/v1.11.0...v1.12.0) (2026-11-14)


### Bug Fixes

* post an OpenCode answer that was read before its text was there ([08b949f](https://github.com/zhangxiangliang/herdrchat/commit/08b949f9ec42df86c42d8768665454a7c6165883))


### Features

* show Zhipu's GLM Coding Plan limits under OpenCode's posts ([9a3214a](https://github.com/zhangxiangliang/herdrchat/commit/9a3214ae2029856677b3a03d3a01aa4bfd91bab1))

# [1.11.0](https://github.com/zhangxiangliang/herdrchat/compare/v1.10.2...v1.11.0) (2026-11-14)


### Features

* tell when a newer herdrchat is out, and update it from the chat or a terminal ([1d72302](https://github.com/zhangxiangliang/herdrchat/commit/1d723028befdd654859c55b7b15ace19e56a7384))

## [1.10.2](https://github.com/zhangxiangliang/herdrchat/compare/v1.10.1...v1.10.2) (2026-11-14)


### Bug Fixes

* post the screen when a message you sent left nothing in the agent's records ([1a7dfd8](https://github.com/zhangxiangliang/herdrchat/commit/1a7dfd8fbba846d646b396ef79e568d6b893ca3c))

## [1.10.1](https://github.com/zhangxiangliang/herdrchat/compare/v1.10.0...v1.10.1) (2026-11-14)


### Bug Fixes

* call Claude Code "claude" in the footer, and fill it in after a restart ([cc6bf10](https://github.com/zhangxiangliang/herdrchat/commit/cc6bf10f6e75b4b39fcd0cb30fcfa62a0fcc5c50))

# [1.10.0](https://github.com/zhangxiangliang/herdrchat/compare/v1.9.0...v1.10.0) (2026-11-14)


### Features

* show the branch, context, and 5-hour and 7-day limits under each post ([3123a90](https://github.com/zhangxiangliang/herdrchat/commit/3123a900ab84eba4a263f57b50bb6c6d25746318))

# [1.9.0](https://github.com/zhangxiangliang/herdrchat/compare/v1.8.1...v1.9.0) (2026-11-14)


### Features

* say under each post which harness and model it came from ([a17f23c](https://github.com/zhangxiangliang/herdrchat/commit/a17f23cc92dace37350aca7c01639a3238452e0f))

## [1.8.1](https://github.com/zhangxiangliang/herdrchat/compare/v1.8.0...v1.8.1) (2026-11-14)


### Bug Fixes

* show marks in overview names without a backslash ([6b7368d](https://github.com/zhangxiangliang/herdrchat/commit/6b7368dfdba095589b8dbf57bc0e2a16c345d42c))

# [1.8.0](https://github.com/zhangxiangliang/herdrchat/compare/v1.7.0...v1.8.0) (2026-11-14)


### Features

* answer Codex's questions from its own log ([024c3a2](https://github.com/zhangxiangliang/herdrchat/commit/024c3a2b7829897029d4071e1e52aa2e1618c626))

# [1.7.0](https://github.com/zhangxiangliang/herdrchat/compare/v1.6.0...v1.7.0) (2026-11-14)


### Features

* answer Claude Code's and Codex's dialogs through their own hook ([b0077ba](https://github.com/zhangxiangliang/herdrchat/commit/b0077ba6e60f5777c0ab3074c93d268cf9cc2e73))

# [1.6.0](https://github.com/zhangxiangliang/herdrchat/compare/v1.5.0...v1.6.0) (2026-11-13)


### Bug Fixes

* give a card to a dialog that waited before the bot started, and keep it through a restart ([41a5c40](https://github.com/zhangxiangliang/herdrchat/commit/41a5c40b4ddd18a8dbea368aef5fd18909e89e69))


### Features

* read OpenCode through its own API: its conversation, its questions and permissions ([3793c12](https://github.com/zhangxiangliang/herdrchat/commit/3793c12641943fde6c174ce2b5ce3d897bdf017a))

# [1.5.0](https://github.com/zhangxiangliang/herdrchat/compare/v1.4.1...v1.5.0) (2026-11-13)


### Bug Fixes

* take a moment offline for what it is, not for a revoked /auth ([9998825](https://github.com/zhangxiangliang/herdrchat/commit/9998825c6d1a9b4a4d1af0af9fc2dcf88c9f5450))


### Features

* give Feishu cards Feishu's own icons, buttons that fit their words, and state tags ([954e716](https://github.com/zhangxiangliang/herdrchat/commit/954e716088a0bfedfec15cd1b2d228008397f616))
* read Codex as fully as Claude Code: its log, its approvals, its room name ([16b945e](https://github.com/zhangxiangliang/herdrchat/commit/16b945ef91c31b258209ef33be0fa04097ab411a))

## [1.4.1](https://github.com/zhangxiangliang/herdrchat/compare/v1.4.0...v1.4.1) (2026-11-13)


### Bug Fixes

* tell you when a message cannot be passed on, instead of dropping it ([baed7f5](https://github.com/zhangxiangliang/herdrchat/commit/baed7f57cd71da2352cec6c6072f7048e49a3cd9))

# [1.4.0](https://github.com/zhangxiangliang/herdrchat/compare/v1.3.3...v1.4.0) (2026-11-13)


### Bug Fixes

* never leave a dialog with no card to answer ([d74cfdd](https://github.com/zhangxiangliang/herdrchat/commit/d74cfdd51176edc059e26c15bceb55eefe229cdf))
* tick a multi-select on the Feishu card with no loading, and keep a dialog's key through a resize ([00c3635](https://github.com/zhangxiangliang/herdrchat/commit/00c36350b6dd90de8ef69c99eaa076c1f8ebcf9f))


### Features

* set herdrchat up by answering a few questions, and pair the owner by code ([5654505](https://github.com/zhangxiangliang/herdrchat/commit/5654505e54ad678c3f933d111504b91a901ea977))

## [1.3.3](https://github.com/zhangxiangliang/herdrchat/compare/v1.3.2...v1.3.3) (2026-11-13)


### Bug Fixes

* say up front that herdrchat is built on herdr and needs it ([30760a8](https://github.com/zhangxiangliang/herdrchat/commit/30760a871a53bdb1dbe2d6169adbb869c1ce4f74))

## [1.3.2](https://github.com/zhangxiangliang/herdrchat/compare/v1.3.1...v1.3.2) (2026-11-13)


### Bug Fixes

* quote the skill's description so its YAML header parses ([655710c](https://github.com/zhangxiangliang/herdrchat/commit/655710c878340526201d5da8a78451d7064fe6de))

## [1.3.1](https://github.com/zhangxiangliang/herdrchat/compare/v1.3.0...v1.3.1) (2026-11-13)


### Bug Fixes

* make herdrchat safe and plain for a first-time user ([7c0c946](https://github.com/zhangxiangliang/herdrchat/commit/7c0c946f53a82175ac10edcec18b7900936d461b))

# [1.3.0](https://github.com/zhangxiangliang/herdrchat/compare/v1.2.1...v1.3.0) (2026-11-13)


### Bug Fixes

* wait a minute for the chat app at start, and log a library's errors as warnings ([8cf676d](https://github.com/zhangxiangliang/herdrchat/commit/8cf676dcf60463b469078b22a4f34d6366e32a34))


### Features

* align Feishu and Telegram: pin the waiting card in Telegram, take Feishu's bot menu ([5a4a04f](https://github.com/zhangxiangliang/herdrchat/commit/5a4a04fd92a8d8152b8c193a957d6570965d05fe))

## [1.2.1](https://github.com/zhangxiangliang/herdrchat/compare/v1.2.0...v1.2.1) (2026-11-13)


### Bug Fixes

* hold a message sent while a dialog waits, and never drop it ([a1924cd](https://github.com/zhangxiangliang/herdrchat/commit/a1924cd3ddceca787f78272ae225e8bc20cb6f80))
* never lose a message: keep held ones, catch up on Feishu, say where none goes ([1b8871e](https://github.com/zhangxiangliang/herdrchat/commit/1b8871eb8f98a6e0baff7456339e28af0d0f4ff1))

# [1.2.0](https://github.com/zhangxiangliang/herdrchat/compare/v1.1.2...v1.2.0) (2026-11-13)


### Bug Fixes

* keep Telegram's dialog buttons across a restart ([c210173](https://github.com/zhangxiangliang/herdrchat/commit/c2101736efee28f4284f5d1d9605143acdb8845c))
* pick an option in a question with previews by the arrows and Enter ([4742f0c](https://github.com/zhangxiangliang/herdrchat/commit/4742f0c6c21b6cd06322a032bca22573e26cb8ea))


### Features

* run herdrchat as a service that starts at login and comes back after a crash ([b6b4450](https://github.com/zhangxiangliang/herdrchat/commit/b6b445027a738fd19d70f9a6d94f057a504c5b72))
* show a message another terminal sent with hc send as from that terminal ([2bc3b7a](https://github.com/zhangxiangliang/herdrchat/commit/2bc3b7af2c6e8d15a2523d53737f835f10b94f9f))

## [1.1.2](https://github.com/zhangxiangliang/herdrchat/compare/v1.1.1...v1.1.2) (2026-11-13)


### Bug Fixes

* card the dialog that waits, as drawn, and quiet Telegram by the settings ([66abb59](https://github.com/zhangxiangliang/herdrchat/commit/66abb59df3ffcadbf79502382648b81a328dc247))

## [1.1.1](https://github.com/zhangxiangliang/herdrchat/compare/v1.1.0...v1.1.1) (2026-11-13)


### Bug Fixes

* tick multi-select boxes on the card and send them on Next ([8ac9282](https://github.com/zhangxiangliang/herdrchat/commit/8ac9282a4d0cdf71308468244858aa1b6a5b35af))

# [1.1.0](https://github.com/zhangxiangliang/herdrchat/compare/v1.0.0...v1.1.0) (2026-11-13)


### Bug Fixes

* follow each terminal once, told apart by hc core ids ([fdd9a6d](https://github.com/zhangxiangliang/herdrchat/commit/fdd9a6dc9c117aadbd43959a58263f7285c16373))
* give a group its space's avatar again when the space changes ([cf88745](https://github.com/zhangxiangliang/herdrchat/commit/cf88745066a73f0c3e11dbd96065dc049ceb3692))
* mirror agents only, keep a tab's group, say plainly what failed ([2a80fe5](https://github.com/zhangxiangliang/herdrchat/commit/2a80fe5837520337443088c8720f3ced76b5df3c))
* never leave the bot silent: find hc, check the start, say when down ([dd83afa](https://github.com/zhangxiangliang/herdrchat/commit/dd83afafbe6c0bed56dd724660430f7d6c0385dd))
* wait quietly for an unreachable machine instead of logging every check ([602ac77](https://github.com/zhangxiangliang/herdrchat/commit/602ac770c960f89bc951c6ae3244a49066a3722c))


### Features

* give a new room the conversation before it ([cc5cd11](https://github.com/zhangxiangliang/herdrchat/commit/cc5cd110ec5b5f6c377a93f450ee3795ef6e14c5))
* mirror into Telegram, one topic per tab in the bot's private chat ([9c897f9](https://github.com/zhangxiangliang/herdrchat/commit/9c897f9b33dfa5ab8cb604166534732fc1bc3cfb))

# 1.0.0 (2026-11-12)


### Features

* herdrchat, every hc terminal in Feishu ([7c6833c](https://github.com/zhangxiangliang/herdrchat/commit/7c6833c96ce81521b044a5623933d101b6c5248d))
