# Engineers and experiment designers

[All roles](../../CONTRIBUTING.md)

You can [browse open issues](https://github.com/goodnight000/longhand/issues) or start with a fix of your own. Fork the repository, create a branch from `main`, and [submit a pull request](../../CONTRIBUTING.md#make-a-pull-request).

## Propose a change

Start with a small, testable proposal. For example, describe how a validator should handle two revisions of the same work assigned to different data splits. Include a made-up input and the expected result.

> Two records share a source work. One is in training and the other is in the sealed test set. The validator should flag the conflict before either record is exported.

For a larger experiment, you can [open an issue](https://github.com/goodnight000/longhand/issues/new) to discuss the design before building it.

## Plan the work

- For data tooling, start with the [data playbook](../DATA_PLAYBOOK.md). Keep each writer, source work, dossier, and related revisions in one split. Keep held-out evaluation material out of training.
- For training or serving, check the [model notes](../BASE_MODELS.md) and [research hypotheses](../../ROADMAP.md). If you have access to hidden drafts or answers, disclose that before taking a cold reading assignment.
- For a GB300 run, submit a short proposal as a pull request under `rfcs/`. Include the hypothesis (H1 through H7), `git_sha`, `hf_dataset_sha`, exact Axolotl configuration, estimated GPU-hours, and the blind evaluation result required to ship. The core maintainer group (5–7 leads) manages scheduling, dataset merges, and release decisions.
- Models may help extract input briefs or generate comparison drafts. For revision experiments, exclude every copied AI token from the training loss.

## Provenance for dataset maintainers

Every submission must be traceable to its origin. When assembling a dataset shard, include a Parquet manifest with one record per document. The [data playbook](../DATA_PLAYBOOK.md#4-automated-intake--filtering-datatrove--audits) defines the required fields.

<details>
<summary>Example manifest record shown as JSON</summary>

The identifiers and hash are illustrative. Use the actual document hash, source, rights information, and voice reference for each record.

```json
{
  "doc_id": "pilot-script-0042",
  "sha256": "ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad",
  "author_or_origin": "example-writer",
  "source_repo": "collective_studio",
  "license_spdx": "CC-BY-4.0",
  "tier": 1,
  "pub_year": 2026,
  "author_death_year": null,
  "translator_death_year": null,
  "pd_scope": "not_applicable",
  "mode": "script",
  "voice_ref_id": "voice-0042",
  "style_coordinates": {
    "density": "spare",
    "distance": "warm",
    "register": "spoken",
    "pacing": "propulsive"
  },
  "human_authorship_attestation": true
}
```

</details>
