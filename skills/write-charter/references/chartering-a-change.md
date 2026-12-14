# Chartering a change

Part of [write-charter](../SKILL.md). A landed fix, PR, feature, configuration, data, dependency, or environment change—or a removal—gets its own charter. Re-running the original reproduction check is *checking*; revisiting the failure and its neighbourhood under varied conditions is *testing* (Michael Bolton, ["When A Bug Isn't Really Fixed"](https://developsense.com/blog/2011/01/when-a-bug-isnt-really-fixed), ["Making Progress on Regression Testing"](https://developsense.com/blog/2024/07/making-progress-on-regression-testing)).

1. **Frame the mission around the change** and size scope to what it touches and who it could hurt.
2. **Confirm the change is actually in the build or version under test** (commit SHA, release version, or deployed URL). If you cannot verify that, record it as a readiness gap before testing.
3. **Learn what changed** from the change description, release notes, or diff (when the charter names the diff as an oracle). Ask if anything is unclear, and write down what concrete input or state actually exercises the changed path (step 6 of [write-charter](../SKILL.md)).
4. **Explore the change and its neighbourhood:** nearby features, sibling controls, other target settings, edge data, and data created *before* the change.
5. **For claimed fixes, use the original `BUG-NN` entries as oracles:** test both the original conditions and varied conditions, and record your observations under the original entry (for example, `not reproduced in 5 tries under original conditions on desktop; not tried on phone`). Never label a fix `FIXED` or `NOT FIXED`. Any new problem you uncover gets a new `BUG-NN` entry.
