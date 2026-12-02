# EOVS retrospective and spreadsheet-audit Agent Skill

[简体中文](README.md) · [Skill instructions](eovs-retro/SKILL.md) · [MIT license](LICENSE)

[![Regression checks](https://github.com/jsksjosk199-lang/eovs-retro-skill/actions/workflows/ci.yml/badge.svg?branch=main&event=push)](https://github.com/jsksjosk199-lang/eovs-retro-skill/actions/workflows/ci.yml) · Python 3.12 · Linux / Windows

A Chinese-language Agent Skill for the EOVS low-carbon enterprise operation simulation. Reconcile pricing, demand, staffing, production, inventories, cash, equity and carbon compliance across quarters; compare decisions with competitors and inspect Excel formulas. The workflow grew out of an anonymized retrospective of a campus competition, not a guarantee of future results. The public Skill was packaged after the event.

## Reproduce the synthetic demo

No competition account, server or private workbook is needed:

```sh
git clone https://github.com/jsksjosk199-lang/eovs-retro-skill.git
cd eovs-retro-skill
python -m pip install -r requirements.txt
python -B eovs-retro/scripts/audit_match.py eovs-retro/assets/demo-match.json --out demo-output
python -B -m unittest discover -s tests -v
```

Verified on 2026-12-02 with Python 3.12.16 and openpyxl 3.1.5: **60 reconciliation checks passed, 0 failed, 3 advisory warnings; 17/17 behavior tests passed.** These are results from invented demo inputs and software tests, not a real competition record or a predictive benchmark.

## Install and use

Copy the `eovs-retro` directory into your Codex skills folder (see [Chinese instructions](README.md#安装与调用)), then request an analysis with the current round's permitted data and workbook: “Use eovs-retro to compare these two quarterly plans, reconcile cash and carbon compliance, mark missing evidence, and teach me which spreadsheet cells to check. Do not modify the source file.”

The skill is for analysis and teaching, not submitting decisions. The spreadsheet inspector does not recalculate Excel formulas. Private team identities, original platform records, credentials and teaching videos are not included and must not be uploaded to a public issue.

If this helps your simulation practice or teaching, you are welcome to bookmark it with a Star and report a reproducible synthetic issue [here](https://github.com/jsksjosk199-lang/eovs-retro-skill/issues).
