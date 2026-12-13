# AGENTS.md

Packages Ultralytics YOLO models as [Cog](https://github.com/replicate/cog) images and deploys them to Replicate; there is no installable package.

## Core Principles (CRITICAL)

**Less is more. The simplest solution is the best solution.** The action hierarchy for every change: **Delete > Replace > Add**.

1. **Solve at the owner**: Put behavior in the code path that owns or observes it. For fixes, never guard a symptom with a staleness check, initialization flag, skip-first-call branch, or `try/except` around broken logic; relocate the trigger and delete the wrong path. For features, extend the existing owner rather than creating a parallel abstraction.
2. **Search and reuse first**: Search the whole repository before creating a feature, component, helper, workflow, or utility. Reuse or adapt what exists, consolidate in-scope duplication in the shared owner, and delete duplicate paths. Three similar lines beat a helper nobody else calls.
3. **Delete and modify existing code before creating new code**: Bugfixes are net-negative by default unless deletion and relocation are demonstrably impossible. A new file must first prove it cannot fit cleanly in an existing owner.
4. **Keep scope minimal**: Implement only the simplest complete solution. Avoid impossible-state handling, speculative flags, compatibility shims, policy scaffolding, and unrelated cleanup. Tests are out of scope by default — rely on existing coverage and focused validation; only an uncovered, high-risk regression path justifies minimal new test code.
5. **Ship zero-regression, production-ready changes**: Understand what you remove instead of retaining broken code as insurance. Remove unused imports, functions, types, files, and comments; run relevant cleanup checks; and thoroughly debug and validate the changed owner. Do not break existing features or workflows unless the PR intentionally removes them with evidence.

**Review gate:** for every addition, the reviewer decides whether deleting or changing existing code would have fixed the problem instead — if it would, that is a blocking finding. A missing or thin PR description is never itself a finding.

NEVER push to `main`. NEVER force push. Always start work in a new git worktree (`git worktree add`) on a feature branch and open a PR — never edit the primary checkout directly, it may hold in-flight work.

## PR Workflow

After opening a PR:

1. Wait for the automated PR review and auto-format commit from Ultralytics Actions (`format.yml`), then pull and address every finding.
2. Review the full diff in-session against the Core Principles, performance, and the review gate above, then batch the fixes into one commit and push. After each round of bot or human commits, pull and resume the same reviewer on `<last-reviewed-sha>..HEAD` plus anything that delta could have invalidated. Repeat until the local head matches the live head.
3. Hand off or merge only on a clean final pass: one cold full-diff review returning LGTM with no findings, on a head that is still live at merge time.
4. Never fight other commits: Ultralytics Actions pushes auto-format and header commits, and multiple users may work on the same PR. `git pull --rebase` before pushing; never reset or revert commits you did not author.
5. After the PR merges, clean up: remove local worktrees and branches for it, then `git checkout main && git pull`.

## Commands

```bash
uv pip install -r requirements.txt --torch-backend cpu # CI install (CPU torch); never bare pip install

# Local smoke test (test_prediction.py supports only yolo11n and custom)
python yolo11n/download.py && python test_prediction.py --model yolo11n --image assets/bus.jpg

# Build, test, deploy one model from inside its leaf dir (weights first; ../../assets from yolo26/<task>/)
cd yolo11n && python download.py && cog build
cog predict -i image=@../assets/bus.jpg -i conf=0.25 -i iou=0.5 -i return_json=true
cog push # pushes to the cog.yaml image: target; needs cog login / REPLICATE_API_TOKEN

python replicate_metadata.py --dry-run # prints Replicate payloads, calls nothing
```

- `ci.yml`: ubuntu/macos/windows × Python 3.11/3.12; py_compile + `--help`/`--dry-run` of both top-level scripts, `from yolo11n.predict import Predictor`, and YAML-parses every `cog.yaml`. No pytest suite.
- `push.yml`: Python 3.12, Cog CLI v0.9.8; every PR builds and `cog predict`s all nine models; only `main` syncs metadata and pushes.
- `download.py`, `cog`, and `replicate_metadata.py` without `--dry-run` hit the network (weights, Docker, live Replicate API).

## Where to look

- `<model>/predict.py` → Cog `Predictor`; `cog.yaml` → build config (`gpu: false`) and `image:` push target; `download.py` → stages the gitignored `.pt` weights inside the dir for `cog build`; `README.md` → the Replicate model card (synced as `readme`).
- Model dirs: `yolo11n/`, `yolov8s-worldv2/`, `yoloe11s/`, `yolo26/{detect,seg,sem,cls,pose,obb}/`.
- `replicate_metadata.py` → creates missing Replicate models and PATCHes page metadata; per-model copy in `SPECS`, keyed by Replicate slug.
- `.github/workflows/push.yml` → build/test/push matrix (full nested dir paths).

## Conventions

- Shared predictor contract: `Output(image, json_str)`; `predict(image, conf, iou, imgsz, return_json)`; open-vocab models add `class_names`, YOLO26 adds `model_size` (n/s/m/l/x). `cls`/`sem` accept but ignore `conf`/`iou` to keep the signature uniform. `imgsz` defaults: 640, obb 1024, cls 224.
- Cog is pinned to 0.9.8 in `push.yml`, `requirements.txt`, and the README install; predictors rely on its pydantic v1 API (`Output.update_forward_refs(Path=Path)`, required with `from __future__ import annotations`). Newer Cog SDKs break the import; change all three together.
- `ruff.toml` marks `cog.Input` immutable: Cog `Input(...)` parameter defaults are intended, not B008.
- New model: copy a sibling dir, update `cog.yaml` (`image:`, extra `python_packages`), `predict.py`, `download.py`; add the dir to the `push.yml` matrix and a `SPECS` entry.
- No versioned releases: every merge to `main` rebuilds and pushes all nine images.

## Pitfalls

- Dir names ≠ Replicate names (`yoloe11s/` → `ultralytics/yoloe-11s`, `yolo26/detect/` → `ultralytics/yolo26`); run `cog` from the leaf dir so `image:` applies.
- `yolov8s-worldv2`/`yoloe11s` rebuild the model on every request to apply `set_classes` (intended); `yoloe11s` with empty `class_names` loads the prompt-free `yoloe-11s-seg-pf.pt`. Both need the `clip` git package. YOLO26 reloads only when `model_size` changes and stages all five sizes.
- `cog predict` exits 0 when prediction raises, so `push.yml` fails on a `Traceback` in the log.
- `replicate_metadata.py` must send its custom `User-Agent` (Replicate's CDN 403s urllib's default from CI). `cover_image_url` is create-only (PATCH returns 200 but ignores it); `readme`/`weights_url` are update-only.
