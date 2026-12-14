# Family Migration Story for Codex

Turn an e-Devlet ancestry document, GEDCOM export or family notes into a sourced HTML family history and a narrated map documentary.

Adapted from [Fatih Kadir Akın’s Family Migration Story](https://github.com/f/family-migration-story) under the [MIT license](LICENSE). The Codex edition adds Bash-compatible scripts, citation checks and an eSpeak NG preview option. It includes the original research guides, fictional example and Remotion template.

## Install

From this checkout on macOS or Linux, copy the skill to your Codex skills directory.

```bash
mkdir -p "$HOME/.agents/skills"
test ! -e "$HOME/.agents/skills/family-migration-story" &&
  cp -R skills/family-migration-story "$HOME/.agents/skills/"
```

Start a new Codex session and try one of these prompts.

> $family-migration-story Research my GEDCOM file and describe my grandparents’ villages during their childhoods. Create a cited report only.

> $family-migration-story Anne tarafımı araştır. Aile anlatılarını belgelerden ayır. Kaynaklı bir rapor ve Türkçe seslendirmeli bir harita videosu hazırla.

## Test with the fictional family

Run this from the checkout root. The report stays in a temporary folder.

```bash
skill="$PWD/skills/family-migration-story"
work=$(mktemp -d)
python3 -IB "$skill/scripts/tree_tool.py" validate "$skill/assets/example/familytree.json"
python3 -IB "$skill/scripts/render_report.py" "$skill/assets/example/familytree.json" "$skill/assets/example/dossier.json" "$work/report.html"
echo "$work/report.html"
```

## Requirements

- Use Python 3 for GEDCOM and reporting. Install pypdf for text-based e-Devlet PDFs. Check transcribed scans manually.
- Historical research requires web access. Verify claims against the cited sources even when all citation IDs pass validation.
- For video, use Bash, Node.js 20.19+, 22.13+ or 24+, npm, Chromium, FFmpeg and ffprobe. See the [video guide](skills/family-migration-story/references/video-pipeline.md) and [Remotion licensing](https://www.remotion.dev/license).
- Supply a local voice engine such as Yazgi, macOS say or eSpeak NG. Local transcription with faster-whisper is optional. Models and media have independent licensing terms.

## Privacy and evidence

Keep real family files and generated projects outside this public checkout. The [skill](skills/family-migration-story/SKILL.md) defaults to place and date searches and requests permission before using personal names in searches. Check living relatives’ details before sharing. A registration district alone cannot establish a residence or migration route.
