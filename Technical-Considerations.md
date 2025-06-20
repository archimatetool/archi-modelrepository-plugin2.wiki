## Technical Considerations

> [!important]
TL;DR - Do not modify the coArchi2 Git repo or its files manually. If you do you will probably corrupt the model.

- coArchi2 uses Git but this doesn't mean that it uses all of Git's features nor does it mean that you can add things to it. For example, Pull Requests and GPG commit signing are not supported.
- coArchi2 does not used text-based comparison for model files, it uses EMFCompare. So if you attempt to manually resolve diffs in a text editor this may lead to a corrupt model.
- coArchi2 manages diffs internally so that the model doesn't get corrupted. Do not attempt to manually resolve it.
- The model is stored in a file named `model.archimate` in the repository's root directory. Do not move or rename it.
- Any model images are stored in an `images` sub-directory. Do not move or rename it.
- Don't add additional files into the Git repo as these are not managed by coArchi2
- One model, one repository. coArchi2 manages one model per repository (same as coArchi 1).