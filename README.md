# agent-skills

A small pack of original agent skills in the Claude Code / Agent Skills format. Each skill is a folder with a
`SKILL.md` (YAML frontmatter with `name` and `description`), and optionally `scripts/` and `references/`.

## Install

```
git clone <this repo> agent-skills
cp -r agent-skills/job-search-pipeline ~/.claude/skills/       # all projects
cp -r agent-skills/second-brain-memory  <project>/.claude/skills/   # one project
```

Copy only the folders you want. On Windows, copy the folders into `%USERPROFILE%\.claude\skills\`.
Skills load when a task matches their `description`.

## Skills

| Skill | What it does |
|---|---|
| [`job-search-pipeline`](https://github.com/eyupgulcu/job-search-pipeline) | Job feed from public listings, rule-based scoring, open/scam check, ATS-safe CV tailoring from a single facts file, application log. Scripts run on Python 3 (JobSpy and pypdf for the parts that need them). |
| [`second-brain-memory`](https://github.com/eyupgulcu/second-brain-memory) | Durable agent memory in a plain markdown vault: size-budgeted session-start load, one-line global and project-scoped rules, per-session cards safe for parallel sessions, threads, source-linked knowledge notes, receipts, verbatim archiving with a decision log. Optional stdlib-only `brain.py` (prompt-time search, safe edits, receipts, tasks, sync, doctor, update). |
| [`agent-orchestration`](https://github.com/eyupgulcu/agent-orchestration) | A strong main agent plans and verifies; cheaper subagents and external CLIs do labor in the background, in worktrees, with logs and verified reports. |
| [`local-seo-outreach`](https://github.com/eyupgulcu/local-seo-outreach) | Cold outreach to small local businesses with a free one-page visibility report: audit method, message patterns, legal checklist, human approval on every send. |

## Requirements and checks

- `job-search-pipeline`: Python 3.10+, `pip install python-jobspy pypdf`. Each script has `--selftest` or
  `--help`. Personal data goes in `facts.md` (git-ignored), never in the repo.
- `second-brain-memory`: optional `scripts/brain.py` on Python 3.8+, standard library only (git for sync and update); `selftest` included.
- The other skills are text only.

## License

MIT, see `LICENSE`.

## Türkçe

Bu depo, Claude Code ve benzeri ajanlar için dört özgün beceri (skill) içerir. SKILL.md dosyaları İngilizcedir.

- `job-search-pipeline`: İlan akışı, puanlama, ilanın açık ve güvenilir olduğunu kontrol, ATS uyumlu CV
  uyarlama ve başvuru günlüğü. Tek bir gerçekler dosyası (`facts.md`) tek doğru kaynaktır; dosyada olmayan
  hiçbir şey CV'de iddia edilmez. Türkiye için not: kariyer.net ve eleman.net'in herkese açık, taramaya uygun
  bir arayüzü yok; oradaki ilanları elle ya da kayıtlı arama e-postalarıyla günlüğe ekleyin. Askerlik
  durumu ve maaş beklentisi gibi form cevaplarını ajan tahmin etmez, aday verir.
- `second-brain-memory`: Düz markdown kasa içinde kalıcı, kaynak bağlantılı ajan hafızası.
- `agent-orchestration`: Pahalı model planlar ve doğrular, ucuz alt ajanlar işçiliği arka planda yapar.
- `local-seo-outreach`: Küçük yerel işletmelere ücretsiz tek sayfalık görünürlük raporuyla soğuk ulaşım.
  Her gönderimi bir insan onaylar. Yurt dışı gönderimlerden önce ülke bazında yasal durum kontrol edilmelidir.

Kurulum: depoyu klonlayın, istediğiniz klasörleri `~/.claude/skills/` (Windows'ta
`%USERPROFILE%\.claude\skills\`) ya da projenin `.claude/skills/` klasörüne kopyalayın.
