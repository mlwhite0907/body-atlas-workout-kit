# Body Atlas workout production kit

Public input files for generating a consistent exercise-animation library. This package contains no finished generated videos. It contains no personal health data or credentials.

- [Full production instructions](https://raw.githubusercontent.com/mlwhite0907/body-atlas-workout-kit/main/OWNER-PROMPT.txt)
- [Download complete kit ZIP, about 38 MB](https://github.com/mlwhite0907/body-atlas-workout-kit/releases/download/v1.0.0/body-atlas-grok-workout-kit.zip)
- [Exact exercise catalog CSV](https://raw.githubusercontent.com/mlwhite0907/body-atlas-workout-kit/main/exercises.csv)
- [Detailed catalog JSON](https://raw.githubusercontent.com/mlwhite0907/body-atlas-workout-kit/main/inventory.json)
- [Six pilot briefs](https://raw.githubusercontent.com/mlwhite0907/body-atlas-workout-kit/main/PILOTS.md)
- [Front squat prompt](https://raw.githubusercontent.com/mlwhite0907/body-atlas-workout-kit/main/pilot-prompts/squat--front.txt)
- [Side squat prompt](https://raw.githubusercontent.com/mlwhite0907/body-atlas-workout-kit/main/pilot-prompts/squat--side.txt)
- [Small catalog batches, ten exercises per file](https://raw.githubusercontent.com/mlwhite0907/body-atlas-workout-kit/main/batches/index.json)
- [Delivery manifest template](https://raw.githubusercontent.com/mlwhite0907/body-atlas-workout-kit/main/delivery-manifest-template.json)

Scope: 910 exact exercise IDs, 1,820 draft front/side prompts, 1,746 reference photos. Only actual generated, inspected, downloaded files count as delivered animations. The generated-video acceptance manifest in the health app remains separate.

## Reading without downloading the ZIP

Read OWNER-PROMPT.txt first, then PILOTS.md. The pilot IDs are squat, curl, pushup, rdl, press and deadbug. Each has front and side prompt files under pilot-prompts/. After the pilot batch, follow batches/index.json. Each batch contains ten catalog entries and their exact prompts. Photo paths in each entry resolve relative to this repository: prefix them with https://raw.githubusercontent.com/mlwhite0907/body-atlas-workout-kit/main/.

The full prompts.jsonl is also available, but reading the smaller batches is recommended. No access to the private health dashboard is required.

## Rights and review

Photo/dataset source: [Free Exercise DB](https://github.com/yuhonas/free-exercise-db), Unlicense. See EXERCISES-LICENSE.txt. Photo instructions, muscle roles and generated prompts are draft reference material, not certified coaching. Preserve required generator watermarks. The production brief requires review of actual motion and honest provenance.

Generated outputs should be returned through authorized private GitHub Releases or actual downloadable attachments as described in OWNER-PROMPT.txt. Do not upload health records, account identifiers or credentials. This input repository is public so generation tools can read it without signing in.
