# Reviewing model serving changes

I work on KServe. My [cgroup v2 fix](https://github.com/kserve/kserve/pull/6347) helped the model server see a container's CPU limit. Reviewing other people's changes has taught me to ask a second question after a test passes. **What did the user see when the input was almost right?**

## A missing feature should still have a name

An XGBoost request can include every feature in the wrong order. The proposed fix rearranged the columns before prediction. I ran it on Iris with reversed records, columns and a V2 dataframe. All three worked. Then I removed one feature.

Instead of identifying the missing model input, the server gave a pandas index error. [I suggested checking for all required names before reordering](https://github.com/kserve/kserve/pull/6952#issuecomment-8029452251). [The author added the guard and a regression test](https://github.com/kserve/kserve/pull/6952#issuecomment-8057704968) and verified it on XGBoost 2.1.4 and 3.5.0.

## An init container needs the same probe check

A Kubernetes probe can only have one handler. Overriding an HTTP check with an exec check left both handlers on the merged probe. The patch covered regular containers. [I flagged the missing init-container case](https://github.com/kserve/kserve/pull/6380#pullrequestreview-5536333425).

[The discussion identified real templates with that layout](https://github.com/kserve/kserve/pull/6380#pullrequestreview-5580506843). [I retested the revised patch](https://github.com/kserve/kserve/pull/6380#issuecomment-7581922848) after it paired init containers by name.

## A first exercise for a contributor

Start with a model trained on two named columns, `height` and `width`. Give them different values. Before touching the server, write down what each request should do.

| Input | Check |
| --- | --- |
| height 2, width 7 | Record the reference prediction and column order. |
| width 7, height 2 | Check the model receives the same ordered values. Two different inputs can yield the same prediction. |
| height 2 | Check that the error still names width. |
| height 2, Width 7 | Check that the caller can tell which name is wrong. |

Run each case on the base and the patch with the same model and dependency versions. Share the smallest case that changed, the result you expected, the result you got and what you did not test. If the author revises the patch, rerun the same inputs and report what changed.

[More contributions](CONTRIBUTIONS.md) · [Back to my profile](README.md)
