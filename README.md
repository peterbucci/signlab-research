# SignLab research

Studies behind [SignLab](https://github.com/peterbucci/signlab-platform), a workspace for
building sign recognition models. Each study asks one question, fixes its rules before
training and reports what happened.

All of them use five signs: Hello, No, Please, Thank you and Yes. Scores come from isolated
validation clips that also guided model selection, so they are development evidence. They do
not show how well a model recognizes signing on camera.

## Studies

| Question | Answer | Read |
| --- | --- | --- |
| Does correcting wrist centering help? | Dense + Attention improved on all three seeds. TCN and LSTM each lost accuracy on at least one. | [Results](studies/centering-results.md) · [Protocol](studies/centering-protocol.md) |
| Should another classifier replace Dense + Attention? | No. Mamba led by one correct answer across three runs of 694 clips. | [Results](studies/classifiers-results.md) · [Protocol](studies/classifiers-protocol.md) |
| Which landmarks help? | Adding the wrist path raised mean accuracy from 95.91% to 97.07%. | [Results](studies/landmarks-results.md) · [Protocol](studies/landmarks-protocol.md) |
| Does the best classifier change with the input? | No. Mamba led for every input. Its image path goes on to browser testing. | [Results](studies/classifiers-by-inputs-results.md) · [Protocol](studies/classifiers-by-inputs-protocol.md) |
| Should the retrained Dense model become the browser default? | Not yet. It fixed eight first guesses in one session and lost three. | [Browser trial](studies/browser-candidate.md) |
| When is a different landmark detector worth trying? | After a recognition failure points to the tracker. | [Detector options](studies/landmark-detectors.md) |

## Data

The studies train on clips from [PopSign ASL v1.0](https://signdata.cc.gatech.edu/view/datasets/popsign_v1_0/),
provided by Georgia Institute of Technology and Deaf Professional Arts Network under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See how the
[clips were selected and changed](data/popsign-dataset.md).

This repository has no video, landmarks, trained models or participant records.

## Repeat a study

The study code lives in signlab-platform at commit
[`edf0359`](https://github.com/peterbucci/signlab-platform/tree/edf03591cb8659acd5373175adfa4c7d7e61b4b2).

```sh
git clone https://github.com/peterbucci/signlab-platform.git
```

```sh
git -C signlab-platform checkout edf03591cb8659acd5373175adfa4c7d7e61b4b2
```

Then follow the commands in the study's protocol. The PopSign studies need private inputs
that are not published.

## Records

Dated notes from building SignLab. They describe the project on the day they were written.

- [Performance history](records/performance-history.md), with the
  [measurements behind it](benchmarks)
- [Migration from the original SignLab](records/migration.md)
- [Stabilization, 2026-12-22](records/2026-12-22-stabilization.md)
- [Workflow inventory, 2026-12-22](records/2026-12-22-workflow-inventory.md)
- [Archive check, 2026-12-22](records/2026-12-22-archive-check.md)
- [Studio acceptance, 2026-12-23](records/2026-12-23-studio-acceptance.md)

## Where these pages came from

The studies, data page and records were copied from signlab-platform at the commit above.
The wording is unchanged. Links to code and guides point to that same commit.
